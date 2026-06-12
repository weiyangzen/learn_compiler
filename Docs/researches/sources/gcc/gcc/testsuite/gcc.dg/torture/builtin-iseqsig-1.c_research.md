# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-iseqsig-1.c

## Purpose
Checks runtime behavior of `__builtin_iseqsig` for `float`, including how it interacts with zeros, infinities, quiet NaNs, signaling NaNs, and `FE_INVALID`.

## Important APIs/Data Structures
`ftrue` and `ffalse` are small wrappers that assert whether `__builtin_iseqsig(x, y)` should return true or false. `main` uses `volatile float` operands so the comparisons are executed at runtime and pairs each semantic check with a `fetestexcept(FE_INVALID)` assertion plus `feclearexcept` when needed.

## Control Flow
`main` walks a fixed sequence of operand pairs: equal zeros, mixed-sign zeros, unequal finite values, infinities, quiet NaNs, and signaling NaNs. After each call it asserts either that `FE_INVALID` stayed clear or that it was raised exactly when NaN participation requires it.

## Dependencies
The file includes `<fenv.h>`, uses `fetestexcept` and `feclearexcept`, requires `-fsignaling-nans`, IEEE options, and the `fenv_exceptions` target capability.

## Integration Points
This is a runtime semantic regression for a floating-point comparison builtin. It covers not just truth values but the exception model GCC must preserve.

## Risks
The test is xfailed on some PowerPC targets because of a known bug, which documents platform sensitivity. It also depends on the execution environment honoring floating-point exception flags reliably.

## Test/Build Signals
`dg-do run` means the executable must produce the expected boolean and exception behavior. The target xfail note is an explicit signal that the oracle is trusted even where a known backend/runtime issue exists.
