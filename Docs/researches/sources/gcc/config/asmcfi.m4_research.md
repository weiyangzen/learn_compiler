# Research: sources/gcc/config/asmcfi.m4

## Purpose
`asmcfi.m4` adds a tiny configure probe for assembler support of `.cfi_*` call-frame information directives.

## Important APIs/data structures
The file defines one macro, `GCC_AS_CFI_PSEUDO_OP`. It caches the result in `gcc_cv_as_cfi_pseudo_op` and conditionally defines `HAVE_AS_CFI_PSEUDO_OP`.

## Control flow
When expanded, the macro runs `AC_CACHE_CHECK`, compiles a trivial snippet containing `.cfi_startproc` and `.cfi_endproc`, and records `yes` or `no`. On success it emits `AC_DEFINE(HAVE_AS_CFI_PSEUDO_OP, 1, ...)`.

## Dependencies
It depends on Autoconf compile probes and an assembler reachable through the active compiler driver.

## Integration points
The result feeds preprocessor conditionals in GCC code that emits or relies on assembler CFI directives for unwind information.

## Risks
The probe is compile-only and only tests these two directives, so assemblers with partial or quirky CFI support may still pass. Cross-toolchains with wrappers that hide assembler diagnostics are another risk.

## Test/build signals
Signals are the configure log entry for assembler `.cfi` support and the resulting `HAVE_AS_CFI_PSEUDO_OP` definition appearing in generated configuration headers.
