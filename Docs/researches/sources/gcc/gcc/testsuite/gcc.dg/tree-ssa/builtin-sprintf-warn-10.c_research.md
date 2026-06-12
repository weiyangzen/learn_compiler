# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-10.c

## Purpose
Checks floating-point `%a`, `%e`, `%f`, and `%g` range computation for `__builtin_sprintf` and `__builtin_vsprintf`, especially when width or precision comes from `*`. The file header frames it as: 78696 - -fprintf-return-value misoptimizes %.Ng where N is greater than 10 Test to verify the correctness of ranges of output computed for floating point directives.

## Important APIs/data structures
Local entry points are sink, T1, __builtin_sprintf, T2, T, __builtin_vsprintf, and 8 more. the key builtins under test are __builtin_va_list, __builtin_sprintf, __builtin_vsprintf. helper macros include T1, T2, T. the important local data shapes are typedefs va_list.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile effective-target requirements: double64plus skip conditions: not IEEE float layout" { "pdp11-*-* compiler options: -O2 -Wformat -Wformat-overflow -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 179 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. Target gating matters here: architecture width, floating layout, or builtin availability can change the exact dump form or the warning bounds that the test assumes.

## Test/build signals
Modes: compile. Options: -O2 -Wformat -Wformat-overflow -ftrack-macro-expansion=0. Targets: double64plus. Inline expectations: 179 warning check(s), 0 bogus-warning check(s), 0 error check(s).
