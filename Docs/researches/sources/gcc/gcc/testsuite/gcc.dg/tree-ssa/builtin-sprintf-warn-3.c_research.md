# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-warn-3.c

## Purpose
Exercises `_chk` formatting builtins and dynamically allocated destinations with non-constant arguments constrained by propagated ranges. The file header frames it as: Verify that all sprintf built-ins detect overflow involving directives with non-constant arguments known to be constrained by some range of values, and even when writing into dynamically allocated buffers. -O2 (-ftree-vrp) is necessary for the tests involving ranges to pass, otherwise -O1 is sufficient.

## Important APIs/data structures
Local entry points are bos, __builtin_object_size, ALLOC, __builtin_malloc, TEST_SPRINTF, __builtin___sprintf_chk, and 31 more. the key builtins under test are __builtin_object_size, __builtin_malloc, __builtin___sprintf_chk, __builtin_va_list, __builtin_snprintf, __builtin_vsnprintf, __builtin___snprintf_chk, __builtin___vsnprintf_chk, and 2 more. helper macros include NOIPA, LINE, bos, ALLOC, TEST_SPRINTF, T, x, R. the important local data shapes are typedefs size_t.

## Control flow
Most of these tests are straight-line diagnostic matrices: helper macros place the write near the end of a tracked buffer, then functions enumerate format and argument combinations so GCC's warning pass computes exact, bounded, or maybe-overflow byte counts. Observed control-flow markers in the source: 1 `if`, 0 `for`, 1 `while`, and 8 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -Wformat -Wformat-overflow=1 -ftrack-macro-expansion=0

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Diagnostic expectations in the source include 127 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The main risk is a regression in GCC's format-size model: underestimating output suppresses a needed warning, while overestimating output produces noisy false positives or internal overflow when widths and precisions are extreme.

## Test/build signals
Modes: compile. Options: -O2 -Wformat -Wformat-overflow=1 -ftrack-macro-expansion=0. Inline expectations: 127 warning check(s), 0 bogus-warning check(s), 0 error check(s).
