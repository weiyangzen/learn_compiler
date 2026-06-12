# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-26.c

## Purpose
Verifies that negative offsets from in-bounds pointers do not create bogus overflow reports while true short-buffer cases still warn at `-O0`. The file header frames it as: PR middle-end/100307 - spurious -Wplacement-new with negative pointer offset

## Important APIs/data structures
Local entry points are sprintf, nowarn_1m1, nowarn_4m3, warn_2m1, warn_3m1, warn_4m1.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O0 -Wall

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 3 `dg-warning`, 2 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. This file also carries explicit no-warning expectations, so even harmless-looking range or dump changes can flip the test from proving a regression to causing a new false positive.

## Test/build signals
Modes: compile. Options: -O0 -Wall. Inline expectations: 3 warning check(s), 2 bogus-warning check(s), 0 error check(s).
