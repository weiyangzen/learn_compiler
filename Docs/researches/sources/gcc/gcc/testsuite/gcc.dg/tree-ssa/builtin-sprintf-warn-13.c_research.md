# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-13.c

## Purpose
Separates certain overflow, likely overflow, and terminating-NUL overflow for alternate-form octal and hexadecimal integer directives. The file header frames it as: When debugging, define LINE to the line number of the test case to exercise and avoid exercising any of the others. The buffer and objsize macros below make use of LINE to avoid warnings for other lines.

## Important APIs/data structures
Local entry points are INT_MIN, sink, dummy_sprintf, int_range, int_value, buffer, and 6 more. the key builtins under test are __builtin_f, __builtin_sprintf. helper macros include INT_MAX, INT_MIN, LINE, buffer, FUNC, T, R. the important local data shapes are typedefs size_t, wchar_t.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 1 `return`.

## Dependencies
`dg-do` modes: compile effective-target requirements: int32plus compiler options: -O2 -Wall -Wformat-overflow=1 -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 148 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. Target gating matters here: architecture width, floating layout, or builtin availability can change the exact dump form or the warning bounds that the test assumes.

## Test/build signals
Modes: compile. Options: -O2 -Wall -Wformat-overflow=1 -ftrack-macro-expansion=0. Targets: int32plus. Inline expectations: 148 warning check(s), 0 bogus-warning check(s), 0 error check(s).
