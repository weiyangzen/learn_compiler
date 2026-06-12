# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-8.c

## Purpose
Covers null destination pointers, null format strings, and null `%s` arguments across `sprintf`, `snprintf`, `vsprintf`, and `vsnprintf`. The file header frames it as: PR middle-end/78519 - missing warning for sprintf %s with null pointer Also exercises null destination pointer and null format string.

## Important APIs/data structures
Local entry points are null, sink, test_null_dest, T, sprintf, snprintf, and 4 more. the key builtins under test are __builtin_va_list, __builtin_sprintf, __builtin_snprintf, __builtin_vsprintf, __builtin_vsnprintf. helper macros include sprintf, snprintf, vsprintf, vsnprintf, T. the important local data shapes are typedefs va_list.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 1 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -Wformat -Wformat-overflow -Wno-nonnull -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 32 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme.

## Test/build signals
Modes: compile. Options: -O2 -Wformat -Wformat-overflow -Wno-nonnull -ftrack-macro-expansion=0. Inline expectations: 32 warning check(s), 0 bogus-warning check(s), 0 error check(s).
