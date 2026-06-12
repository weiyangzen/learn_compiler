# Research: sources/cmake/Source/CTest/cmCTestRunTest.h

## Purpose
This header declares the per-test execution object used by the multiprocess scheduler to run one test and materialize a `cmCTestTestResult`.

## Important APIs/Data Structures
- Constructor binds a scheduler reference and test index.
- Public configuration APIs include `SetNumberOfRuns`, `SetRepeatMode`, `SetUseAllocatedResources`, and `SetAllocatedResources`.
- Execution/reporting APIs are `CheckOutput`, static `StartTest`, static `StartAgain`, static `StartFailure`, instance `StartTest`, `EndTest`, `ComputeArguments`, `FinalizeTest`, and `ComputeWeightedCost`.
- `EndTestResult` distills the runner outcome into `Passed` and `StopTimePassed` for the scheduler.
- Internal state tracks the active `cmProcess`, accumulated output, failed dependencies, command/arguments, resource assignments, repeat counters, LLVM coverage mode, and total-test count.

## Control Flow
- The interface supports a scheduler-driven lifecycle: configure repeat/resources, start asynchronously, consume output, end/finalize, optionally rerun, then hand the runner back.
- `GetProcessOutput`, `GetTestResults`, and property accessors expose the accumulated result to the scheduler and show-only paths.

## Dependencies
- Depends on `cmCTest`, `cmCTestMultiProcessHandler`, `cmCTestTestHandler`, and `cmProcess`.
- Forward-declares `cmEnvironment` because environment assembly is an implementation detail.

## Integration Points
- The scheduler owns instances and is declared a friend in the reverse direction.
- Resource allocations use the scheduler's `ResourceAllocation` struct, keeping environment publication aligned with scheduler decisions.
- The header-level `getNumWidth` helper standardizes progress/output formatting across start and finish messages.

## Risks
- The class exposes several mutable setters before start, so callers must respect the intended setup order.
- Because the runner carries references into scheduler-owned property tables, object lifetime and callback sequencing are important invariants.

## Test/Build Signals
- The explicit split between static wrappers and instance methods makes it easier to test start-failure and rerun paths separately.
- `EndTestResult` shows the limited surface the scheduler depends on, which is helpful for targeted regression tests around stop-time propagation.
