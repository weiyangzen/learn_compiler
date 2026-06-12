# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-printf-2.c

## Purpose
Ensures comparisons against the return values of `printf`/`fprintf`/`vprintf`/`vfprintf` families are not folded away merely because successful output length is partly knowable.

## Important APIs/Data Structures
- Preprocessor scaffolding: `CAT`, `KEEP`, `T`, `fprintf_chk`, `printf_chk`, `vfprintf_chk`, `vprintf_chk`.
- Builtins referenced directly: `__builtin___fprintf_chk`, `__builtin___fprintf_chk_test_on_line_`, `__builtin___printf_chk`, `__builtin___printf_chk_test_on_line_`, `__builtin___vfprintf_chk`, `__builtin___vfprintf_chk_test_on_line_`, `__builtin___vprintf_chk`, `__builtin___vprintf_chk_test_on_line_`, `__builtin_va_list`.
- Relevant API surface includes: `fprintf`, `fprintf_unlocked`, `printf`, `printf_unlocked`, `test_fprintf`, `test_fprintf_chk`, `test_fprintf_unlocked`, `test_printf`, `test_printf_chk`, `test_printf_unlocked`, `test_vfprintf`, `test_vfprintf_chk`, `test_vprintf`, `test_vprintf_chk`, `vfprintf`, `vprintf`.
- The tests commonly encode expectations through helper macros that emit sentinel calls, compare folded lengths, or attach warning directives to individual format strings.

## Control Flow
A single `test` function sequences many formatted-output calls separated by volatile stores. The volatile variables create stable anchors in the dump so the test can check which calls were rewritten to helpers like `puts`, `putchar`, `fwrite`, or `fputc`, and which calls remain as the original formatted API.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin___fprintf_chk`, `__builtin___fprintf_chk_test_on_line_`, `__builtin___printf_chk`, `__builtin___printf_chk_test_on_line_`, `__builtin___vfprintf_chk`, `__builtin___vfprintf_chk_test_on_line_`, `__builtin___vprintf_chk`, `__builtin___vprintf_chk_test_on_line_`, `__builtin_va_list`.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fdump-tree-optimized" }.

## Integration Points
- Integrates with the GCC testsuite as a compile-only or run-time regression that uses annotated warnings and dump scans to validate middle-end format reasoning.

## Risks
- The central risk is folding a formatted-output call too aggressively, which can lose failure behavior, checked-entry semantics, locale/encoding subtleties, or the exact warning text the testsuite expects.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump-times " fprintf_test_on_line_" 22 "optimized"} } | { dg-final { scan-tree-dump-times " fprintf_unlocked_test_on_line_" 22 "optimized"} } | { dg-final { scan-tree-dump-times " __builtin___fprintf_chk_test_on_line_" 22 "optimized"} } | { dg-final { scan-tree-dump-times " vfprintf_test_on_line_" 8 "optimized"} } | { dg-final { scan-tree-dump-times " __builtin___vfprintf_chk_test_on_line_" 8 "optimized"} } | { dg-final { scan-tree-dump-times " printf_test_on_line_" 22 "optimized"} }.
