# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-25.c

## Purpose
Tracks object size through `alloca`, `malloc`, VLA allocation, and repeated pointer bumps so overflow warnings survive dynamic destination setup. The file header frames it as: PR middle-end/97373 - missing warning on sprintf into allocated destination

## Important APIs/data structures
Local entry points are alloca, malloc, sprintf, sink, test_alloca_range, UR, and 2 more. helper macros include sprintf.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile direct includes: "../range.h" compiler options: -O2 -Wall -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 5 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme.

## Test/build signals
Modes: compile. Options: -O2 -Wall -ftrack-macro-expansion=0. Inline expectations: 5 warning check(s), 0 bogus-warning check(s), 0 error check(s).
