# Research: sources/gcc/gcc/testsuite/gcc.dg/harden-cfr-pr111943.c

## Purpose
Hardening regression that exercises control-flow redundancy instrumentation and protects a previously reported compiler failure mode.

## Important APIs/Data Structures
- Key entry points/functions: `bar`.

## Control Flow
The file is organized around `bar`. It uses 2 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-options "-fharden-control-flow-redundancy --param=max-jump-thread-duplication-stmts=0 -Ofast -fdump-tree-hardcfr -fdump-tree-optimized" `, `dg-require-effective-target indirect_jumps `, `dg-require-effective-target label_values `, `dg-final { scan-tree-dump-times "hardcfr_check" 3 "hardcfr" `, `dg-final { scan-tree-dump-times "hardcfr_check" 3 "optimized" `, and 2 more.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- Expectation brittleness is tied to dump/assembler scanning; benign optimizer wording changes or pass pipeline shifts can break the test without a semantic regression.
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-options "-fharden-control-flow-redundancy --param=max-jump-thread-duplication-stmts=0 -Ofast -fdump-tree-hardcfr -fdump-tree-optimized" `, `dg-require-effective-target indirect_jumps `, `dg-require-effective-target label_values `, `dg-final { scan-tree-dump-times "hardcfr_check" 3 "hardcfr" `, `dg-final { scan-tree-dump-times "hardcfr_check" 3 "optimized" `, `dg-final { scan-tree-dump-times {\(ab\) = PHI .*\(ab\)`, `dg-final { scan-tree-dump-not {\(ab\) = PHI .*\(ab\)`.
- Size signal: 33 source line(s), 1 named function definition(s), 0 loop(s), 2 conditional(s).
