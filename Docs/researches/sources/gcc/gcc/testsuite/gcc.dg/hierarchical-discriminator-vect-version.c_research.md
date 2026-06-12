# Research: sources/gcc/gcc/testsuite/gcc.dg/hierarchical-discriminator-vect-version.c

## Purpose
Debug-info discriminator regression in `hierarchical-discriminator-vect-version.c`, checking line-table stability across loop versioning, unrolling, or vectorization.

## Important APIs/Data Structures
- Key entry points/functions: `test_vectorize`.

## Control Flow
The file is organized around `test_vectorize`. It uses 1 loop construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-options "-O3 -g -ftree-vectorize -fno-vect-cost-model" `, `dg-require-effective-target vect_int `, `dg-final { scan-assembler "\\.loc 1 13 \[0-9\]+ is_stmt 0 discriminator (\[1-9\]\[0-9\]*|0x\[1-9a-fA-F\]\[0-9a-fA-F\]*)" { target gas `.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- Expectation brittleness is tied to dump/assembler scanning; benign optimizer wording changes or pass pipeline shifts can break the test without a semantic regression.
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-options "-O3 -g -ftree-vectorize -fno-vect-cost-model" `, `dg-require-effective-target vect_int `, `dg-final { scan-assembler "\\.loc 1 13 \[0-9\]+ is_stmt 0 discriminator (\[1-9\]\[0-9\]*|0x\[1-9a-fA-F\]\[0-9a-fA-F\]*)" { target gas `.
- Size signal: 19 source line(s), 1 named function definition(s), 1 loop(s), 0 conditional(s).
