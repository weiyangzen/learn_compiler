# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-14.c

## Purpose
Verifies lower-bound and upper-bound reasoning for `%s` when the source string is chosen from arrays and literals of different lengths. The file header frames it as: PR middle-end/79376 - wrong lower bound with %s and non-constant strings in -Wformat-overflow

## Important APIs/data structures
Local entry points are INT_MIN, int_value, int_range, choose_string, sink, dummy_sprintf, and 8 more. the key builtins under test are __builtin_f, __builtin_sprintf. helper macros include INT_MAX, INT_MIN, LINE, buffer, FUNC, T, R, S. the important local data shapes are structs S, typedefs size_t.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 2 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -Wall -Wformat-overflow=1 -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 49 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme.

## Test/build signals
Modes: compile. Options: -O2 -Wall -Wformat-overflow=1 -ftrack-macro-expansion=0. Inline expectations: 49 warning check(s), 0 bogus-warning check(s), 0 error check(s).
