# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-24.c

## Purpose
Prevents loop-carried false positives for fixed-width hexadecimal and decimal formatting into exactly sized arrays. The file header frames it as: PR middle-end/81401 - false positive -Wformat-overflow in a loop

## Important APIs/data structures
Local entry points are f, __builtin_sprintf, g. the key builtins under test are __builtin_sprintf.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 2 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -Wall -Wformat-overflow

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 0 `dg-warning`, 2 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme. This file also carries explicit no-warning expectations, so even harmless-looking range or dump changes can flip the test from proving a regression to causing a new false positive.

## Test/build signals
Modes: compile. Options: -O2 -Wall -Wformat-overflow. Inline expectations: 0 warning check(s), 2 bogus-warning check(s), 0 error check(s).
