# Research: sources/gcc/gcc/fortran/array.cc

## Purpose
This file implements GNU Fortran array reference parsing, array specification parsing/resolution, array constructor parsing and validation, constructor expansion/simplification, and compile-time array shape/size queries.

## Important APIs/Data Structures
- Array reference helpers: `gfc_copy_array_ref`, `match_subscript`, `match_team_or_stat`, and `gfc_match_array_ref`.
- Array specification helpers: `gfc_free_array_spec`, `resolve_array_bound`, `gfc_resolve_array_spec`, `match_array_element_spec`, `gfc_match_array_spec`, `gfc_set_array_spec`, `gfc_copy_array_spec`, and `gfc_compare_array_spec`.
- Constructor parsing and checking: `match_array_list`, `match_array_cons_element`, `walk_array_constructor`, `gfc_match_array_constructor`, `gfc_check_constructor_type`, `gfc_check_iter_variable`, and `gfc_check_constructor`.
- Constructor expansion state: `cons_stack`, global `base`, `iterator_stack *iter_stack`, `expand_info`, `current_expand`, `empty_constructor`, and `empty_ts`.
- Expansion and simplification helpers: `gfc_simplify_iterator_var`, `expand_iterator`, `expand_constructor`, `gfc_expand_constructor`, `gfc_constant_ac`, and `gfc_expanded_ac`.
- Shape/size helpers: `spec_dimen_size`, `spec_size`, `gfc_ref_dimen_size`, `gfc_array_dimen_size`, `gfc_array_size`, `gfc_array_ref_shape`, `gfc_find_array_ref`, and `gfc_is_compile_time_shape`.

## Control Flow
Array reference parsing starts in `gfc_match_array_ref`. It recognizes normal subscripts in parentheses, coarray cosubscripts in brackets, optional `TEAM=`, `TEAM_NUMBER=`, and `STAT=` clauses, and records dimension kinds such as element, range, star, this-image, or unknown. `match_subscript` handles each dimension and rejects invalid BOZ literals, bad strides, and illegal coarray stars.

Array specification parsing starts in `gfc_match_array_spec`. It consumes normal dimension specs and optional codimensions, classifies the result as explicit, assumed shape, deferred, assumed size, implied shape, or assumed rank, and enforces dimension-count and standard-version constraints. Resolution later calls `gfc_resolve_array_spec`, which resolves bound expressions, checks specification-expression requirements, and normalizes negative compile-time extents to zero size.

Array constructors are parsed by `gfc_match_array_constructor`, with support for both `(/ ... /)` and Fortran 2003 `[...]` syntax plus optional type-specs. Constructor elements may be expressions or implied-DO lists. Resolution calls `gfc_resolve_array_constructor`, which resolves iterator expressions, rejects invalid polymorphic/abstract cases, and checks consistent constructor element types. Character constructors receive extra length handling in `gfc_resolve_character_array_constructor`.

Constructor expansion uses `expand_constructor` and `expand_iterator` with a shared `current_expand` work-function callback. The same traversal machinery counts elements, extracts a selected element, builds an expanded constructor, or checks constantness. Size and shape queries use either array specs, array refs, constructor expansion, or stored `shape` arrays depending on the expression form.

## Dependencies
- GNU Fortran front-end infrastructure from `gfortran.h`, including `gfc_expr`, `gfc_array_ref`, `gfc_array_spec`, `gfc_constructor`, `gfc_iterator`, `gfc_symbol`, `gfc_ref`, and `locus`.
- Parser and matcher helpers from `parse.h` and `match.h`.
- Constructor list helpers from `constructor.h`.
- GMP `mpz_t` arithmetic for bounds, sizes, trip counts, and shapes.
- Option and standards globals such as `flag_coarray`, `flag_max_array_constructor`, `GFC_STD_F2003`, `GFC_STD_F2008`, and `GFC_STD_F2018`.

## Integration Points
- Parser code calls the matching functions when it sees array references, declarations, coarray designators, and constructors.
- Symbol table integration occurs in `gfc_set_array_spec`, which adds dimension/codimension attributes and attaches specs to symbols.
- Resolver integration occurs through `gfc_resolve_expr`, `gfc_specification_expr`, `gfc_resolve_iterator`, `gfc_check_constructor_type`, and character constructor length resolution.
- Simplification and constant folding integrate through `gfc_simplify_expr`, `gfc_is_constant_expr`, and constructor expansion callbacks.
- Dependency/shape analysis uses `gfc_dep_compare_expr`, `gfc_dep_difference`, and the size/shape helpers in this file.

## Risks
- Parser routines mutate partially built refs/specs and rely on cleanup paths; missing cleanup or locus restoration can leave invalid state after failed matches.
- Global traversal state (`base`, `iter_stack`, `current_expand`, `constructor_ts`, and related flags) makes recursive constructor processing sensitive to save/restore mistakes.
- Coarray parsing has extra dimension accounting and team/stat rules; off-by-one errors can corrupt rank/corank handling.
- Constructor expansion can be expensive, so `flag_max_array_constructor` is used as a guard. Regressions here can make large implied-DO constructors costly.
- Character constructor length logic handles nested constructors and explicit type-spec lengths; changing it can duplicate diagnostics or mishandle padding/truncation.

## Test/Build Signals
- Build signal: successful Fortran front-end compilation validates parser/resolver contracts and constructor helper declarations.
- Parser tests should cover ordinary array refs, sections, strides, vector subscripts, assumed-size stars, coarray refs, `TEAM=`, `TEAM_NUMBER=`, `STAT=`, and dimension-limit errors.
- Declaration tests should cover explicit, deferred, assumed-shape, assumed-size, implied-shape, assumed-rank, codimension, and rank+corank boundary cases.
- Constructor tests should cover typed and untyped constructors, nested constructors, implied-DO iterators, duplicate iterator detection, BOZ/NULL rejection, character length rules, zero-size arrays, and max-constructor limits.
- Shape/size tests should exercise array specs, refs, sections with strides, constructor sizes, unknown/class arrays, and compile-time shape detection.
