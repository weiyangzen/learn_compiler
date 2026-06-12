# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/ieee/compare-fp-4.c

## Purpose
This file is a GCC `gcc.c-torture/execute` regression testcase for IEEE floating-point semantics, NaN/Inf behavior, and ordered/unordered comparisons. Its job is to verify that the compiler preserves expected behavior under runtime execution, usually by calling `abort()` on mismatches and returning normally only when the generated code is correct. The active surface centers on iuneq, ieq, iltgt, ine, iunlt, ilt, and 7 more.

## Important APIs/Data Structures
- Defined functions or harness entry points: iuneq, ieq, iltgt, ine, iunlt, ilt, and 7 more.
- Declared external helpers or libc hooks: abort.
- Preprocessor controls used to steer the testcase: TEST, ORD, UNORD, UNEQ, UNLT, UNLE, and 3 more.
- File-scope variables that carry expected values or side effects: pinf, ninf, NaN.
- Compiler builtins referenced directly: __builtin_isunordered, __builtin_inf, __builtin_nan.

## Control Flow
Execution reaches the interesting path through iuneq, ieq, iltgt, ine, iunlt, ilt, and 7 more. Visible control constructs include 2 `if`, 2 `for`, 1 `return`.

## Dependencies
- Library/runtime calls visible in the source: abort.
- Compiler-provided builtin entry points: __builtin_isunordered, __builtin_inf, __builtin_nan.
- Harness compile options materially shape coverage: -fno-trapping-math.

## Integration Points
The testcase plugs into the DejaGnu `gcc.c-torture/execute` harness, which compiles the file, runs it on the target, and treats abnormal termination as a regression signal. `main` or `main_test` provides the harness entry boundary, with helper routines partitioning specific optimization or runtime checks. The explicit action contract is `run`.

## Risks
- Most checks are extremely compact, so small optimizer or libc-behavior changes can flip the outcome without leaving much diagnostic context beyond `abort()`.
- Floating-point environment details such as NaN payload encoding, signed zero, and excess precision can vary across targets and are a common source of fragile regressions.

## Test/Build Signals
- Harness mode: run.
- Compile options recorded in the source: -fno-trapping-math.
- Failure is signaled through `abort()`, so the testcase is pass/fail with little intermediate output.
