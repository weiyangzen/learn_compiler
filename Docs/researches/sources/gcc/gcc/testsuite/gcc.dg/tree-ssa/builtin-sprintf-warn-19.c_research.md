# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-19.c

## Purpose
Ensures `_Bool` and enum ranges feed the same byte-count logic as plain integers for overflow diagnostics. The file header frames it as: PR tree-optimization/80397 - missing -Wformat-overflow with arguments of enum types

## Important APIs/data structures
Local entry points are sink, integer_range, integer_value, R, T, __builtin_sprintf, and 2 more. the key builtins under test are __builtin_sprintf. helper macros include R, T, LLI. the important local data shapes are enums types.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 1 `if`, 0 `for`, 0 `while`, and 1 `return`.

## Dependencies
`dg-do` modes: compile effective-target requirements: int32plus compiler options: -O2 -Wall -Wformat-overflow=1 -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 21 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. Target gating matters here: architecture width, floating layout, or builtin availability can change the exact dump form or the warning bounds that the test assumes.

## Test/build signals
Modes: compile. Options: -O2 -Wall -Wformat-overflow=1 -ftrack-macro-expansion=0. Targets: int32plus. Inline expectations: 21 warning check(s), 0 bogus-warning check(s), 0 error check(s).
