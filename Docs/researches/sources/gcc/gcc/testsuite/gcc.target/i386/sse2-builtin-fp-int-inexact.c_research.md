# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-builtin-fp-int-inexact.c

## Purpose
This file adapts the generic builtin inexactness torture test to the SSE2 runtime harness. It specifically checks that `-fno-fp-int-builtin-inexact` remains correct when the x86 backend uses SSE2 math builtins and the floating-point environment is observable.

## Important APIs/Data Structures
- Headers: `sse2-check.h`, `../../gcc.dg/torture/builtin-fp-int-inexact.c`.
- Preprocessor helpers/macros: `main_test`, `ARCH_MAIN`.

## Control Flow
- There is almost no local control flow: preprocessing configures the compilation environment, then the included source contributes the real test body.

## Dependencies
- Effective-target requirements: `fenv_exceptions`, `sse2`.
- Primary compiler options: `-O2 -msse2 -mfpmath=sse -fno-fp-int-builtin-inexact`.

## Integration Points
- It bridges a generic torture testcase into the i386 target testsuite by remapping the test entry point name and providing the SSE2 harness glue expected by the included file.

## Risks
- Coverage is intentionally narrow: these runtime tests usually validate one intrinsic family or one regression shape with hand-picked inputs rather than exhaustive numerical edge cases.

## Test/Build Signals
- Mode: `run`.
- Required effective targets: `fenv_exceptions`, `sse2`.
- Key compile flags: `-O2 -msse2 -mfpmath=sse -fno-fp-int-builtin-inexact`.
