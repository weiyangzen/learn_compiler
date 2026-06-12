# Research: sources/gcc/gcc/testsuite/gcc.dg/ifcvt-3.c

## Purpose
If-conversion optimization test for `ifcvt-3.c`, checking whether branches are converted to branchless form or otherwise preserved as expected.

## Important APIs/Data Structures
- Key entry points/functions: `foo`.
- Important data shapes: `s64`.

## Control Flow
The file is organized around `foo`. It uses 2 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile { target { { aarch64*-*-* i?86-*-* x86_64-*-* `, `dg-options "-fdump-rtl-ce1 -O2 --param max-rtl-if-conversion-unpredictable-cost=100" `, `dg-final { scan-rtl-dump "3 true changes made" "ce1" `, `dg-final { scan-assembler-not "sub\.*\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+\.*" { target { aarch64*-*-* `.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- Expectation brittleness is tied to dump/assembler scanning; benign optimizer wording changes or pass pipeline shifts can break the test without a semantic regression.
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile { target { { aarch64*-*-* i?86-*-* x86_64-*-* `, `dg-options "-fdump-rtl-ce1 -O2 --param max-rtl-if-conversion-unpredictable-cost=100" `, `dg-final { scan-rtl-dump "3 true changes made" "ce1" `, `dg-final { scan-assembler-not "sub\.*\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+\.*" { target { aarch64*-*-* `.
- Size signal: 19 source line(s), 1 named function definition(s), 0 loop(s), 2 conditional(s).
