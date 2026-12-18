# Requirements for repeatable agent loops

A system that runs an agent workflow must support three operations through
its native interface. Each operation has a separate acceptance criterion.

| Operation | Required behavior |
| --- | --- |
| Run | Use a live model to perform a task. Given the same workflow version, state, and observation, the controller must select the same next state and request the same action with the same arguments. |
| Replay | Use a complete run record to reproduce the ordered decisions, requested actions, and terminal outcome. Replay must make zero live model calls, external tool calls, or external writes. |
| Evaluate | Run independent live trials on a fixed fixture. Report how often trials reach the expected outcome and how often their outcomes agree with each other. |

These requirements apply across frameworks, model providers, and storage
backends.

## Workflow and controller requirements

**R1. Define the task contract.** Each workflow must declare its version,
input format, allowed decisions and tool requests, validation rules, success
criteria, maximum number of model attempts, and terminal outcomes. A workflow
that permits uncertainty must define an outcome for insufficient evidence.
The contract must define when two outcomes are equivalent. For triage, that
can mean assigning the same category. For coding, different patches can be
equivalent if they pass the same acceptance tests. Exact wording matters only
when the contract requires it.

**R2. Capture the starting conditions.** At the start of a run, the system
must save the task input and identify the exact instructions, tool
definitions, validator, model configuration, and initial workspace revision
or saved fixture. It must record immutable versions when available and mark
any dependency version the provider leaves unknown.

**R3. Give the controller authority over transitions.** The model may propose
a structured decision or tool request. The controller alone must decide
whether to accept it, select the next step, and enforce the attempt limit.

**R4. Record observations that affect decisions.** The controller must
determine each transition from the workflow version, current state, and
recorded observations. If a clock value, random choice, tool response, or
completion order can change a decision, the system must record it and supply
it as an explicit input to that transition.

**R5. Validate before acting.** The controller must check the proposal's
structure and every task-specific condition the contract allows it to verify.
It must count the first model attempt toward the limit. On rejection, it must
record the reason and give that feedback to the model if another attempt
remains. If the final attempt fails validation, the controller must record
exhaustion as a failure and stop.

**R6. Confirm external writes.** Before a trusted adapter sends an approved
write, the system must durably record the intended operation and its stable
identifier. After confirmation, it must retain the receipt. If an interrupted
write may have succeeded, recovery must reuse the identifier and either check
the destination or use its idempotency support to prevent a duplicate effect.
If the status remains unknown, the system must pause for reconciliation. It
may report success only after it confirms every required effect.

**R7. Verify each replay step.** The run record must preserve the order of
model and tool requests, their arguments and results, validation decisions and
reasons, state transitions, effect receipts, and the terminal outcome. Replay
must recompute each transition and requested action from recorded
observations and compare them with the record. It must stop at the first
divergence, identify the step, and report the missing observation or the
expected and actual values.

## Evaluation and reporting

The workflow owner supplies each saved fixture, its expected outcome, the
number of trials, and the target pass rate. The system must start every trial
in a fresh session and workspace from the same fixture. The report must
identify the fixture, workflow version, and model version, including any
version the provider leaves unknown.

For each fixture, the report must give the trial count, counts by outcome,
correct count, and failure count. It must report two measurements separately.

- **Correctness** is the number of trials equivalent to the expected outcome
  divided by all trials. Failed and exhausted runs stay in the denominator.
  Report the observed pass rate alongside the owner's target. Any statistical
  confidence claim must be identified separately from the observed rate.
- **Pairwise agreement** is the number of unordered pairs with equivalent
  outcomes divided by the number of pairs compared. Report both counts and
  identify which outcomes enter the comparison. With fewer than two
  comparable trials, report that there are no pairs to compare.

## Worked example — issue triage

The workflow answers “Does this bug report contain enough information to
verify a fix?” The input is a saved issue body. The required evidence is the
observed behavior, the expected behavior, and a verification step.

The model proposes a decision and a list of missing evidence fields. A
`ready` decision requires an empty list. A `needs_info` decision requires
at least one of the three fields. A contradictory proposal consumes one
attempt and the validator must identify the contradiction. The controller
maps an accepted decision to its configured label using the decision alone.

Consider the saved report “Open a project and choose Export. The application
crashes.” It gives the observed behavior and a reproduction step. It omits
the expected behavior, so the fixture expects `needs_info`. A proposal of
`ready` with an empty list passes structural validation and scores as
incorrect against this fixture.

## Acceptance tests

| Test | Required observation |
| --- | --- |
| Successful replay | Record a run with a tool call, a rejected proposal, and a successful retry. Replay reproduces every transition, action argument, and the final outcome. Counters at the live model, external tool, and write adapters each read zero during replay. |
| First divergence | In one copy of the record, remove a required tool response. In another, change the next requested action. Replay stops at the affected step in each copy and reports the missing response or the expected and actual actions. |
| Bounded failure | With a limit of two attempts, supply two invalid proposals. The record contains both rejection reasons and an exhaustion failure. The system makes exactly two model attempts and zero external writes. |
| Interrupted write | Have the destination accept a write, then interrupt the worker before it saves the receipt. Recovery confirms the original effect or pauses with an unresolved status. The destination receives at most one effective write. |
| Independent trials | Run the same saved fixture repeatedly. Each trial starts with a fresh session and workspace. The per-fixture report accounts for every trial, including failures and exhaustion in the correctness denominator. |
| Metric sanity check | For the crash fixture above, let four trials choose `ready` and one choose `needs_info`. Correctness must be **1/5**. Of the ten unordered pairs, six pair two `ready` decisions, so pairwise agreement must be **6/10**. |
