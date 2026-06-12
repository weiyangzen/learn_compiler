# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-5.c

## Purpose
Guards against a bootstrap false positive in a realistic path-manipulation loop that trims a prefix before formatting into a large local buffer. The file header frames it as: PR bootstrap/77676 - powerpc64 and powerpc64le stage2 bootstrap fail Test case from comment 6 on the bug.

## Important APIs/data structures
Local entry points are bar, foo, __builtin_strstr, __builtin_sprintf, i. the key builtins under test are __builtin_strstr, __builtin_sprintf. the important local data shapes are structs A.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 1 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -Wall -Werror

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme.

## Test/build signals
Modes: compile. Options: -Wall -Werror.
