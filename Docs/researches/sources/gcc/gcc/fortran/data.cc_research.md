# Research: sources/gcc/gcc/fortran/data.cc

## Purpose
`data.cc` supports resolution of Fortran `DATA` statements. It assigns DATA initializers to symbols, handles array elements/sections, implied-do indexing, repeated values, structure components, substrings, complex part inquiries, and normalizes final constructor layout after all DATA statements are processed.

## Important APIs and Data Structures
- `gfc_assign_data_value` is the main exported assignment routine. It applies an rvalue initializer to an lvalue symbol/subobject at an offset, optionally with a repeat count.
- `gfc_advance_section` advances array section iteration state and recomputes the linear array offset.
- `gfc_get_section_index` initializes section indices, vector offsets, and the first linear offset for a DATA array section.
- `gfc_formalize_init_value` normalizes a symbol’s initializer after DATA processing.
- Internal helpers include `get_array_index`, `find_con_by_component`, `create_character_initializer`, `formalize_structure_cons`, and `formalize_init_expr`.
- Important structures are `gfc_expr`, `gfc_ref`, `gfc_array_ref`, `gfc_constructor`, `gfc_constructor_base`, `gfc_component`, `gfc_symbol`, `gfc_typespec`, and GMP `mpz_t` offsets.

## Control Flow
`gfc_assign_data_value` starts from the lvalue symbol and its existing initializer. It walks the lvalue reference chain, creating missing parent initializer expressions as needed. For array refs, it creates array constructors, computes linear offsets from element subscripts or incoming section indices, checks bounds, splits or truncates repeated constructor ranges when overwriting, and inserts constructor nodes. For component refs, it creates structure constructors and finds or appends component constructor entries. For inquiry refs, it handles complex `RE`/`IM` assignment after emitting a standards error path for data-implied-do objects that are not valid scalar components/elements.

After the reference chain, it checks for nonstandard reinitialization, builds character/substring initializers with truncation and bounds diagnostics, rejects derived nonpointer DATA objects with default initialization, copies/converts non-character rvalues, validates pointer assignment when needed, and installs the final expression either on the symbol or the last constructor.

`gfc_get_section_index` initializes each dimension’s current index from range start, element, vector constructor, or lower-bound fallback and computes the linear offset. `gfc_advance_section` increments the first advanceable dimension, handles positive/negative strides and vector constructors, resets wrapped dimensions, then recomputes the offset.

`gfc_formalize_init_value` recursively normalizes initializer expressions. Array constructors are recursed into; structure constructors are rebuilt in declared component order with `NULL` entries for missing components.

## Dependencies
The file includes `gfortran.h`, `data.h`, and `constructor.h`. It depends on expression simplification, constant checking, bounds/standard diagnostics, constructor insertion/lookup/removal, type conversion, pointer assignment checking, array spec sizing, character expression allocation, GMP arithmetic, MPFR/MPC complex fields, and line-map source-order comparisons.

## Integration Points
The comments identify `resolve.cc` DATA traversal as a caller of `gfc_assign_data_value`. Later translation paths such as structure and array initializer conversion consume the initializer trees produced here. The constructor API is central to sparse/repeated array initialization. `data.h` exposes the routines for the DATA resolver.

## Risks
- Linear offsets use GMP internally but constructor lookups use `mpz_get_si`, so very large DATA offsets can exceed implementation assumptions.
- Repeat range overwrite logic mutates constructor ranges and splay-tree keys; mistakes can lose initializers or corrupt lookup.
- Character substring initialization must handle one-based Fortran bounds, zero-length destinations, Hollerith representation, padding, and truncation consistently.
- Structure constructor formalization intentionally does not free the old constructor base due to historical testsuite instability, which is a known memory/ownership concern.
- DATA reinitialization ordering depends on source locations and can vary between declaration-style and DATA statement initializers.

## Test and Build Signals
Useful signals include DATA tests for arrays, sections, vector subscripts, implied-do, repeated constants, partial structure initialization, character substrings, Hollerith constants, complex `RE`/`IM`, pointer DATA assignments, reinitialization warnings, bounds diagnostics, and default-initialized derived type rejection. Build signals include no assertion failures in constructor range splitting, section advancement, and structure normalization.
