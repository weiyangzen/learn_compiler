# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-20.c

## Purpose
Checks that a `%s` fed by a wide-string byte sequence still produces an overflow warning for a tiny destination object. The file header frames it as: PR tree-optimization/87034 - missing -Wformat-overflow on a sprintf %s with a wide string.

## Important APIs/data structures
Local entry points are sprintf, void, test. the important local data shapes are structs S, typedefs wchar_t.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile effective-target requirements: 4byte_wchar_t compiler options: -O2 -Wall -Wformat-overflow -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 1 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. Target gating matters here: architecture width, floating layout, or builtin availability can change the exact dump form or the warning bounds that the test assumes.

## Test/build signals
Modes: compile. Options: -O2 -Wall -Wformat-overflow -ftrack-macro-expansion=0. Targets: 4byte_wchar_t. Inline expectations: 1 warning check(s), 0 bogus-warning check(s), 0 error check(s).
