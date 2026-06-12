# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/sync-1.c

Context note: /* { dg-message "note: '__sync_fetch_and_nand' changed semantics in GCC 4.4" "fetch_and_nand" { target *-*-* } 0 } */ /* { dg-message "note: '__sync_nand_and_fetch' changed semantics in GCC 4.4" "nand_and_fetch" { target *-*-* } 0 } */ /* { dg-options "-ffat-lto-objects" } */

## Purpose
This file is a GCC c-torture compile-only regression test. It keeps a minimized reproducer around `test_op_ignore, test_fetch_and_op, test_op_and_fetch, test_compare_and_swap` so the testsuite can re-check a compiler edge case involving DejaGnu directives that constrain targets or add compiler options. The file is intentionally self-contained and exists to exercise parser, optimizer, RTL expansion, or code-generation paths rather than to implement reusable program logic.

## Important APIs/Data Structures
Named functions under test: `test_op_ignore`, `test_fetch_and_op`, `test_op_and_fetch`, `test_compare_and_swap`, `test_lock`. User-defined aggregates mentioned in the file: `S`. 12 file-scope declarations are present; representative entries include `signed char sc;; unsigned char uc;; signed short ss;; unsigned short us;`. Harness-facing metadata: `dg-message` (note: '__sync_fetch_and_nand' changed semantics in GCC 4.4), `dg-message` (note: '__sync_nand_and_fetch' changed semantics in GCC 4.4), `dg-options` (-ffat-lto-objects).

## Control Flow
There is no runtime oracle requirement; successful compilation itself is the primary pass condition. Within the reproducer, GCC is forced through control concentrated in `test_op_ignore`, `test_fetch_and_op`, `test_op_and_fetch`, `test_compare_and_swap`, `test_lock`. That keeps the interesting expression graph alive long enough for front-end lowering and later optimization/codegen stages to encounter the original bug shape.

## Dependencies
It avoids external project-local dependencies and relies almost entirely on the compiler plus any implicit libc declarations tolerated by the selected dialect. DejaGnu metadata also makes the test dependent on target filtering or option injection from the testsuite harness.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles this file under the `gcc.c-torture` rules. Target selectors and `dg-*` options feed directly into the harness command line and determine where the test is expected to run. Compile-only cases integrate at the compiler boundary: they are valuable when a bug would previously crash GCC, ICE, warn incorrectly, or mis-handle legalization before link/run.

## Risks
Because this is compile-only, it does not prove runtime correctness; it only guards against regressions visible during compilation. Harness options and skip rules can hide failures on unsupported targets, so interpretation depends on the exact test matrix.

## Test/Build Signals
Primary signal: GCC must accept the translation unit without an internal compiler error or incorrect compile-time failure. Additional build signals come from DejaGnu directives that inject flags or skip unsupported targets.
