# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-27.c

## Purpose
Tests `-O0` overflow detection for string literals referenced through end-relative pointer arithmetic. The file header frames it as: PR middle-end/100325 - missing warning with -O0 on sprintf overflow with pointer plus offset

## Important APIs/data structures
Local entry points are S, sprintf, nowarn_d10_s9, warn_d10_s10. helper macros include S.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O0 -Wall

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 1 `dg-warning`, 1 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. This file also carries explicit no-warning expectations, so even harmless-looking range or dump changes can flip the test from proving a regression to causing a new false positive.

## Test/build signals
Modes: compile. Options: -O0 -Wall. Inline expectations: 1 warning check(s), 1 bogus-warning check(s), 0 error check(s).
