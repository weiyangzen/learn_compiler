# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-9.c

## Purpose
Builds a range-driven matrix for `%s`, width, precision, and integer formatting where the warning pass must reason about non-constant bounds precisely. The file header frames it as: Helper to expand function to either __builtin_f or dummy_f to make debugging GCC easy.

## Important APIs/data structures
Local entry points are INT_MIN, dummy_sprintf, sink, FUNC, buffer, T, and 7 more. the key builtins under test are __builtin_f. helper macros include INT_MAX, INT_MIN, LINE, FUNC, buffer, T, R. the important local data shapes are typedefs size_t.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 1 `while`, and 3 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -Wformat -Wformat-overflow=2 -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 69 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme.

## Test/build signals
Modes: compile. Options: -O2 -Wformat -Wformat-overflow=2 -ftrack-macro-expansion=0. Inline expectations: 69 warning check(s), 0 bogus-warning check(s), 0 error check(s).
