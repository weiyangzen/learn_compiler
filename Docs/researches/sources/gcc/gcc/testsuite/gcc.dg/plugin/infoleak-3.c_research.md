# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/infoleak-3.c

## Purpose
This analyzer regression test checks `-Wanalyzer-exposure-through-uninit-copy` on `copy_to_user` calls whose size is bounded by a runtime upper limit rather than a literal constant. It specifically exercises Linux-style `min_t` and `if (copy_sz > sizeof(...)) copy_sz = sizeof(...)` patterns so the analyzer can distinguish fully initialized structs from partially initialized ones.

## Important APIs/Data Structures
`struct st` holds two `u32` fields and is the copied payload. `min_t` is a statement-expression macro that simulates the Linux kernel upper-bound idiom. `copy_to_user` comes from `test-uaccess.h` and is the sink the analyzer models. `__analyzer` support is enabled indirectly through `../analyzer/analyzer-decls.h` and `-fanalyzer`.

## Control Flow
Each `test_*_full_init` function initializes both fields, computes a bounded size, and expects no warning on `copy_to_user`. Each `test_*_partial_init` leaves `s.b` uninitialized, computes the same bounded size, and expects an exposure warning. The file repeats that pattern across different bound shapes: `min_t` with variable on left or right, casts through `int` and `unsigned int`, and explicit comparisons.

## Dependencies
The file depends on `test-uaccess.h` for the modeled user-copy helpers and on `../analyzer/analyzer-decls.h` for analyzer support. It assumes GCC’s statement-expression extension because `min_t` uses GNU C syntax. The test only runs when the `analyzer` effective target is available.

## Integration Points
This source integrates with GCC’s analyzer testsuite through `dg-do compile`, `dg-options "-fanalyzer"`, and embedded `dg-warning`/`dg-bogus` directives. It is a consumer of analyzer modeling for `copy_to_user`, not a plugin implementation itself.

## Risks
The test is sensitive to analyzer reasoning about upper bounds and partial initialization. If the analyzer stops inferring that `copy_sz` is capped at `sizeof(s)`, the fully initialized cases may regress to false positives or the partial cases may stop warning. The comments contain a minor typo (`s.y`) that does not affect semantics but could mislead a reader.

## Test/Build Signals
Build signal is successful compilation with `-fanalyzer`. Success requires `dg-bogus` on fully initialized cases and `dg-warning "exposure"` on partially initialized ones. No runtime execution is involved.

