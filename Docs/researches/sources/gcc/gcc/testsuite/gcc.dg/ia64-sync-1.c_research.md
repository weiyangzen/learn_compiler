# Research: sources/gcc/gcc/testsuite/gcc.dg/ia64-sync-1.c

## Purpose
IA-64 atomic/synchronization lowering test, using `ia64-sync-1.c` to verify code generation around legacy `__sync_*` builtins.

## Important APIs/Data Structures
- Key entry points/functions: `do_noret_si`, `do_noret_di`, `main`.

## Control Flow
The file is organized around `do_noret_si`, `do_noret_di`, `main`. It uses 3 conditional construct(s), 3 `abort` path(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do run `, `dg-require-effective-target sync_int_long `, `dg-options `, `dg-options "-march=i486" { target { { i?86-*-* x86_64-*-* `, `dg-options "-mcpu=v9" { target sparc*-*-* `, `dg-message "note: '__sync_fetch_and_nand' changed semantics in GCC 4.4" "" { target *-*-* `.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do run `, `dg-require-effective-target sync_int_long `, `dg-options `, `dg-options "-march=i486" { target { { i?86-*-* x86_64-*-* `, `dg-options "-mcpu=v9" { target sparc*-*-* `, `dg-message "note: '__sync_fetch_and_nand' changed semantics in GCC 4.4" "" { target *-*-* `.
- Size signal: 76 source line(s), 3 named function definition(s), 0 loop(s), 3 conditional(s).
- Runtime oracle signal: 0 assert call(s) and 3 abort path(s) are present, indicating executable self-checks rather than pure compile-only coverage.
