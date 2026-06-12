# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-fp-int-inexact.c

## Purpose
Checks that builtin integer-like rounding operations do not raise `FE_INEXACT` when `-fno-fp-int-builtin-inexact` is in effect. It is both a standalone runtime test and a shared implementation file included by architecture- or mode-specific wrappers.

## Important APIs/Data Structures
`LOCAL_FNS` defines local `ceil`, `floor`, `round`, and `trunc` variants in three precisions so a fallback libcall cannot accidentally raise inexact and hide a compiler bug. `TEST` evaluates one builtin call on `1.5` and checks `fetestexcept(FE_INEXACT)`. `FN_TESTS` expands that across float, double, and long double builtin spellings.

## Control Flow
`main_test` runs the four builtin families. When `ARCH_MAIN` is not defined, `main` calls `main_test` and exits. When the file is included by another test, that wrapper supplies the surrounding harness and options.

## Dependencies
The file includes `<fenv.h>` and uses `fetestexcept`, plus GCC builtin rounding functions and the `noinline,noclone` attributes. DejaGnu requires the `fenv_exceptions` effective target and passes `-fno-fp-int-builtin-inexact` in the standalone case.

## Integration Points
This is the shared core for multiple tests in the GCC torture suite. It bridges front-end option handling, builtin expansion, and floating-point exception behavior.

## Risks
The test assumes the local shadow functions are sufficient to keep libc behavior from contaminating the signal. It also focuses specifically on `FE_INEXACT`; a compiler could still mishandle other exception or precision concerns without being caught here.

## Test/Build Signals
`dg-do run` means the executable must observe a clean exception state after every builtin call. The `ARCH_MAIN` guard is the signal that this source is intended to be both standalone and include-able.
