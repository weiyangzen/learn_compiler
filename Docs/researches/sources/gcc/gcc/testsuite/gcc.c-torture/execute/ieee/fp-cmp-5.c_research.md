# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/ieee/fp-cmp-5.c

## Purpose
This file is a GCC `gcc.c-torture/execute` regression testcase for IEEE floating-point semantics, NaN/Inf behavior, and ordered/unordered comparisons. Its job is to verify that the compiler preserves expected behavior under runtime execution, usually by calling `abort()` on mismatches and returning normally only when the generated code is correct. The active surface centers on test_isunordered, test_not_isunordered, test_isless, test_not_isless, test_islessequal, test_not_islessequal, and 8 more. Source comments preserve additional intent: Like fp-cmp-4.c, but test that the setcc patterns are correct..

## Important APIs/Data Structures
- Defined functions or harness entry points: test_isunordered, test_not_isunordered, test_isless, test_not_isless, test_islessequal, test_not_islessequal, and 8 more.
- Declared external helpers or libc hooks: abort, exit, __builtin_isunordered, __builtin_isless, __builtin_islessequal, __builtin_isgreater, and 2 more.
- Preprocessor controls used to steer the testcase: NAN.
- Struct data models under test: try, test.
- Compiler builtins referenced directly: __builtin_isunordered, __builtin_isless, __builtin_islessequal, __builtin_isgreater, __builtin_isgreaterequal, __builtin_islessgreater.

## Control Flow
Execution reaches the interesting path through test_isunordered, test_not_isunordered, test_isless, test_not_isless, test_islessequal, test_not_islessequal, and 8 more. Visible control constructs include 2 `if`, 2 `for`, 12 `return`.

## Dependencies
- Library/runtime calls visible in the source: abort, exit.
- Compiler-provided builtin entry points: __builtin_isunordered, __builtin_isless, __builtin_islessequal, __builtin_isgreater, __builtin_isgreaterequal, __builtin_islessgreater.

## Integration Points
The testcase plugs into the DejaGnu `gcc.c-torture/execute` harness, which compiles the file, runs it on the target, and treats abnormal termination as a regression signal. `main` or `main_test` provides the harness entry boundary, with helper routines partitioning specific optimization or runtime checks. The explicit action contract is `run`.

## Risks
- Most checks are extremely compact, so small optimizer or libc-behavior changes can flip the outcome without leaving much diagnostic context beyond `abort()`.
- Floating-point environment details such as NaN payload encoding, signed zero, and excess precision can vary across targets and are a common source of fragile regressions.

## Test/Build Signals
- Harness mode: run.
- Failure is signaled through `abort()`, so the testcase is pass/fail with little intermediate output.
- Successful completion usually returns or calls `exit(0)`, matching standard torture-test conventions.
