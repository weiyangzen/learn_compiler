# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-17.c

## Purpose
A narrow no-ICE regression for `__int128` values used as data, width, precision, and positional arguments in `sprintf` formats. The file header frames it as: PR tree-optimization/80497 - ICE at -O1 and above on valid code on x86_64-linux-gnu in "tree_to_uhwi"

## Important APIs/data structures
Local entry points are fn0, __builtin_sprintf, fn1. the key builtins under test are __builtin_sprintf.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile effective-target requirements: int128 compiler options: -O2 -Wall -Wformat-overflow

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. Target gating matters here: architecture width, floating layout, or builtin availability can change the exact dump form or the warning bounds that the test assumes.

## Test/build signals
Modes: compile. Options: -O2 -Wall -Wformat-overflow. Targets: int128.
