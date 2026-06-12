# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-23.c

## Purpose
Maps `-Wrestrict` overlap and may-overlap diagnostics across raw pointers, arrays, nested structs, unions, and flexible-array layouts. The file header frames it as: PR tree-optimization/35503 - Warning about restricted pointers?

## Important APIs/data structures
Local entry points are sink, T, __builtin_sprintf, test_ptr, test_ptr_plus, test_array_1_dim, and 13 more. the key builtins under test are __builtin_sprintf. helper macros include S10, T, PFX, TT, T1, T2, T3. the important local data shapes are structs S, S2, S3.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 2 `if`, 0 `for`, 4 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -Wno-format-overflow -Wrestrict -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 185 `dg-warning`, 2 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. This file also carries explicit no-warning expectations, so even harmless-looking range or dump changes can flip the test from proving a regression to causing a new false positive.

## Test/build signals
Modes: compile. Options: -O2 -Wno-format-overflow -Wrestrict -ftrack-macro-expansion=0. Inline expectations: 185 warning check(s), 2 bogus-warning check(s), 0 error check(s).
