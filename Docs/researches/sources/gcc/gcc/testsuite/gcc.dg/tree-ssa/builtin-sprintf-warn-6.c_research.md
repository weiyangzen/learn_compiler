# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-6.c

## Purpose
Shows that conversions to narrower unsigned types still preserve enough range information to suppress bogus `snprintf` failures. The file header frames it as: PR middle-end/77721 - -Wformat-overflow not uses arg range for converted vars Test to verify that the correct range information is made available to the -Wformat-lenght check to prevent warnings.

## Important APIs/data structures
Local entry points are abort, snprintf, fuchar, fschar, fushrt, fshrt, and 6 more.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 14 `if`, 0 `for`, 0 `while`, and 10 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -Wformat -Wformat-overflow -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-not "abort" "optimized"

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme.

## Test/build signals
Modes: compile. Options: -O2 -Wformat -Wformat-overflow -fdump-tree-optimized. Dump checks: scan-tree-dump-not "abort" "optimized".
