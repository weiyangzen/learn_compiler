# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-iseqsig-2.c

## Purpose
Replays the `__builtin_iseqsig` semantic and exception checks from `builtin-iseqsig-1.c`, but for `double`.

## Important APIs/Data Structures
`ftrue` and `ffalse` wrap `__builtin_iseqsig` on `double`. `main` uses `volatile double` locals, quiet/signaling NaN constructors, and `fetestexcept`/`feclearexcept` to observe both comparison results and `FE_INVALID`.

## Control Flow
The execution sequence mirrors the float test: zeros, finite mismatches, infinities, quiet NaNs, and signaling NaNs. After each comparison, `main` checks whether invalid was or was not raised as required.

## Dependencies
This file depends on `<fenv.h>`, `-fsignaling-nans`, IEEE options, and the `fenv_exceptions_double` effective target. It shares the same PowerPC xfail annotation as the float variant.

## Integration Points
It extends builtin comparison coverage to `double` precision, ensuring GCC preserves semantics and exception behavior across precision-specific builtin lowering paths.

## Risks
Like the float version, it depends on reliable floating-point exception support in the runtime environment. Platform-specific NaN handling bugs can invalidate the signal, which is why the file carries a target xfail for known cases.

## Test/Build Signals
`dg-do run` requires the full runtime matrix to succeed. The `fenv_exceptions_double` requirement is the key build-time signal that the environment must support double-precision exception tracking.
