# Research: sources/gcc/gcc/testsuite/gcc.dg/ia64-sync-4.c

## Purpose
IA-64 atomic/synchronization lowering test, using `ia64-sync-4.c` to verify code generation around legacy `__sync_*` builtins.

## Important APIs/Data Structures
- Key entry points/functions: `compare_and_swap`, `foo`.

## Control Flow
The file is organized around `compare_and_swap`, `foo`. It uses 1 loop construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- Included headers/modules: `stdbool.h`.
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-require-effective-target sync_int_long `, `dg-options "-O2 -finline-functions" `, `dg-options "-march=i486" { target { { i?86-*-* x86_64-*-* `, `dg-options "-mcpu=v9" { target sparc*-*-* `.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-require-effective-target sync_int_long `, `dg-options "-O2 -finline-functions" `, `dg-options "-march=i486" { target { { i?86-*-* x86_64-*-* `, `dg-options "-mcpu=v9" { target sparc*-*-* `.
- Size signal: 23 source line(s), 2 named function definition(s), 1 loop(s), 0 conditional(s).
