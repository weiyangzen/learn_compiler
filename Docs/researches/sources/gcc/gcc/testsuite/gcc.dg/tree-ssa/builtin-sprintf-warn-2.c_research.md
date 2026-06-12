# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-2.c

## Purpose
Provides a broad level-2 warning matrix for constant and non-constant strings, wide strings, integers, casts, and bit-fields stored into bounded buffers. The file header frames it as: When debugging, define LINE to the line number of the test case to exercise and avoid exercising any of the others. The buffer and objsize macros below make use of LINE to avoid warnings for other lines.

## Important APIs/data structures
Local entry points are buffer, objsize, T, __builtin_sprintf, test_s_const, test_s_nonconst, and 3 more. the key builtins under test are __builtin_sprintf, __builtin_va_list. helper macros include LINE, buffer, objsize, T. the important local data shapes are structs Arrays, typedefs size_t, wchar_t, UChar.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 1 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -Wformat -Wformat-overflow=2 -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 101 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme.

## Test/build signals
Modes: compile. Options: -Wformat -Wformat-overflow=2 -ftrack-macro-expansion=0. Inline expectations: 101 warning check(s), 0 bogus-warning check(s), 0 error check(s).
