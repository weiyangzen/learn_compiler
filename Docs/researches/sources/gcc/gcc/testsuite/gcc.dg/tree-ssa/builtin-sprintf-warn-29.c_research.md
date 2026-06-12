# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-29.c

## Purpose
Uses `strlen` on packed members and flexible arrays to guard against Ranger-era false positives, especially on ILP32 targets. The file header frames it as: PR tree-optimization/104119 - unexpected -Wformat-overflow after strlen in ILP32 since Ranger integration

## Important APIs/data structures
Local entry points are malloc, sprintf, strlen, sink, test_decl, test_alloc_5_8, and 1 more. the important local data shapes are typedefs size_t.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 1 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -Wall -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 7 `dg-warning`, 14 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. This file also carries explicit no-warning expectations, so even harmless-looking range or dump changes can flip the test from proving a regression to causing a new false positive.

## Test/build signals
Modes: compile. Options: -O2 -Wall -ftrack-macro-expansion=0. Inline expectations: 7 warning check(s), 14 bogus-warning check(s), 0 error check(s).
