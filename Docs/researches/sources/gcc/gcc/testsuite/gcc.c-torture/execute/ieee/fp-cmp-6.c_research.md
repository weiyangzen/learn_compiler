# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/ieee/fp-cmp-6.c

## Purpose
This file is a GCC `gcc.c-torture/execute` regression testcase for IEEE floating-point semantics, NaN/Inf behavior, and ordered/unordered comparisons. Its job is to verify that the compiler preserves expected behavior under runtime execution, usually by calling `abort()` on mismatches and returning normally only when the generated code is correct. The active surface centers on main, link_error.

## Important APIs/Data Structures
- Defined functions or harness entry points: main, link_error.
- Declared external helpers or libc hooks: link_error, abort, exit.
- File-scope variables that carry expected values or side effects: dnan, x.

## Control Flow
Execution reaches the interesting path through main, link_error. Visible control constructs include 9 `if`, 1 `for`.

## Dependencies
- Library/runtime calls visible in the source: abort, exit.

## Integration Points
The testcase plugs into the DejaGnu `gcc.c-torture/execute` harness, which compiles the file, runs it on the target, and treats abnormal termination as a regression signal. `main` or `main_test` provides the harness entry boundary, with helper routines partitioning specific optimization or runtime checks. The explicit action contract is `run`.

## Risks
- Most checks are extremely compact, so small optimizer or libc-behavior changes can flip the outcome without leaving much diagnostic context beyond `abort()`.
- Results are optimization-sensitive because parts of the contract only exist when GCC folds calls or emits fortified builtins under optimized builds.
- Floating-point environment details such as NaN payload encoding, signed zero, and excess precision can vary across targets and are a common source of fragile regressions.

## Test/Build Signals
- Harness mode: run.
- Failure is signaled through `abort()`, so the testcase is pass/fail with little intermediate output.
- Successful completion usually returns or calls `exit(0)`, matching standard torture-test conventions.
