# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-11.c

## Purpose
Exercises `%s` and `%ls` precision handling with narrow and wide strings so `-Wformat-overflow` computes bounded output sizes without false positives near `INT_MAX`. The file header frames it as: PR middle-end/79275 - -Wformat-overflow false positive exceeding INT_MAX in glibc sysdeps/posix/tempname.c

## Important APIs/data structures
Local entry points are INT_MIN, int_value, size_value, int_range, sink, dummy_sprintf, and 9 more. the key builtins under test are __builtin_f, __builtin_sprintf. helper macros include INT_MAX, INT_MIN, LINE, buffer, FUNC, T, IR, SR, and 1 more. the important local data shapes are typedefs size_t, wchar_t.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 1 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -Wall -Wformat-overflow=1 -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 116 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme.

## Test/build signals
Modes: compile. Options: -O2 -Wall -Wformat-overflow=1 -ftrack-macro-expansion=0. Inline expectations: 116 warning check(s), 0 bogus-warning check(s), 0 error check(s).
