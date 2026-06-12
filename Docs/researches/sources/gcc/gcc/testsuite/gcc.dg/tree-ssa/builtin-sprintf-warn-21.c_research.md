# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-21.c

## Purpose
Distinguishes safe `snprintf` truncation-free member writes from real truncation cases when prior stores constrain string length. The file header frames it as: PR tree-optimization/83431 -Wformat-truncation may incorrectly report truncation

## Important APIs/data structures
Local entry points are snprintf, strcpy, test_assign_nowarn, test_strcpy_nowarn, test_warn. the important local data shapes are structs S, typedefs size_t.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -Wall -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 6 `dg-warning`, 7 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. This file also carries explicit no-warning expectations, so even harmless-looking range or dump changes can flip the test from proving a regression to causing a new false positive.

## Test/build signals
Modes: compile. Options: -O2 -Wall -ftrack-macro-expansion=0. Inline expectations: 6 warning check(s), 7 bogus-warning check(s), 0 error check(s).
