# Research: sources/coccinelle/bundles/parmap/parmap/tests/testexceptions.ml

## Purpose
Regression test for exception propagation in Parmap workers, specifically guarding against crashes or segmentation faults when mapped functions raise.

## Important APIs/Data Structures
- Enables `Parmap.debugging true`.
- Runs `Parmap.parmap` with a function that always `failwith`.
- Wraps the call in `try ... with _ -> ... exit 0`.

## Control Flow
The program intentionally triggers an exception in worker code. If the exception is propagated or handled safely, the outer handler prints a success message and exits normally.

## Dependencies
Depends only on `Parmap` and standard exception handling.

## Integration Points
This is a targeted safety test for worker failure paths inside the library's process orchestration and marshaling logic.

## Risks
It treats any caught exception as success, so it does not distinguish exception classes. The test is narrowly scoped to crash avoidance rather than detailed exception semantics.

## Test/Build Signals
Success means the process exits normally after printing the success message instead of crashing with `SIGSEGV` or hanging.
