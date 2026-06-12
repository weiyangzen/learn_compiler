# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-16.c

## Purpose
Stress-tests width and precision argument typing across integral, floating, enum, and 128-bit cases so the warning pass does not overflow internally or ICE. The file header frames it as: PR middle-end/80364 - sanitizer detects signed integer overflow in gimple-ssa-sprintf.c

## Important APIs/data structures
Local entry points are sink, get_value, W, P, V, T, and 5 more. the key builtins under test are __builtin_sprintf. helper macros include W, P, V, T. the important local data shapes are enums WidthEnum, PrecEnum, typedefs size_t, wchar_t, schar_t, uchar_t, sshort_t, ushort_t, sint_t, uint_t, and 6 more.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 9 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile effective-target requirements: int32plus compiler options: -O2 -Wall -Wformat-overflow=1 -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 92 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. Target gating matters here: architecture width, floating layout, or builtin availability can change the exact dump form or the warning bounds that the test assumes.

## Test/build signals
Modes: compile. Options: -O2 -Wall -Wformat-overflow=1 -ftrack-macro-expansion=0. Targets: int32plus. Inline expectations: 92 warning check(s), 0 bogus-warning check(s), 0 error check(s).
