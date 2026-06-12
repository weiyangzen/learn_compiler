# Chunk Research: chunk_3665aee68fec_0001

Source path: `sources/llvm-project/polly/lib/External/isl/isl_map.c`
Line range: 1-9846

## Scope

This chunk covers the first 9,846 lines of `isl_map.c`, the main implementation file for isl map, set, basic map, and basic set operations used by Polly's vendored isl copy. The code implements most of the public and internal manipulation APIs for Presburger sets and relations up through emptiness/equality entry points, ending inside `isl_basic_set_check_equal_space`.

The file treats `isl_basic_set`, `isl_set`, and many set operations as aliases or wrappers around `isl_basic_map` and `isl_map`. Conversions such as `bset_to_bmap`, `bset_from_bmap`, `set_to_map`, and `set_from_map` are central: a set is represented as a map with no input dimensions and set dimensions stored in output/range positions.

## APIs And Data Defined

Major API groups visible in this chunk:

- Dimension and offset queries: `isl_basic_map_dim`, `isl_map_dim`, `isl_set_dim`, tuple dimension helpers, total dimension helpers, constraint count helpers, variable/coefficient offset helpers, and tuple/parameter compatibility checks.
- Space and identifier accessors/mutators: `*_peek_space`, `*_get_space`, tuple name/id setters and resetters, dimension name/id accessors, `*_find_dim_by_name`, `*_find_dim_by_id`, and `*_reset_user`.
- Local space and div extraction: `isl_basic_map_get_divs`, `isl_basic_map_get_local_space`, `isl_basic_map_from_local_space`, `isl_basic_map_div_is_known`, `isl_basic_map_mark_div_unknown`, `isl_basic_map_compute_divs`, and set/map wrappers.
- Allocation and ownership: `isl_basic_map_alloc_space`, `isl_basic_map_alloc`, `isl_basic_set_alloc_space`, `isl_map_alloc_space`, copy/dup/free functions, copy-on-write helpers, grow helpers, and constructors for empty, universe, natural-universe, identity, positive orthant, and half-spaces.
- Constraint storage operations: allocation, freeing, dropping, and adding equality/inequality rows; inequality-to-equality conversion; constraint negation; fix and bound APIs; and constraint filtering by involved dimensions.
- Dimension mutation and projection: drop, eliminate, remove, insert, add, move, project out, project onto, project all parameters, project selected parameters, and set projection-to-map APIs.
- Div cleanup and quantifier-related logic: removing divs involving dimensions, bounds insertion before Fourier-Motzkin, modulo-pattern detection/substitution, unknown div removal, redundant div dropping callers, and explicit div computation through lexicographic optimization.
- Map/set relational operations: intersection, domain/range intersection, factor intersection, union, disjoint union, apply domain/range, reverse, wrapped reverse, domain/range extraction, domain/range maps, underlying/overlying set conversions, sum, negation, floordiv, lexicographic order maps, lexicographic min/max, dimension min/max, deltas, delta maps, translation maps, and identity maps.
- Predicates: rational/integer status, rational-point detection, parameter-domain tests, involvement checks, local-variable checks, transformation checks, tuple equality, space tuple equality, subset/equality tests, and empty/plain-empty tests.

Important local data structures and state:

- `isl_basic_map` stores `ctx`, `dim`, reference count, flags, allocated constraint storage (`block`, `block2`), row-pointer arrays (`ineq`, `eq`, `div`), capacities (`c_size`, `extra`), active counts (`n_eq`, `n_ineq`, `n_div`), and optional cached `sample`.
- `isl_map` stores `ctx`, reference count, space, flags, number/capacity of basic maps, basic-map array `p`, and cached simple hulls.
- `struct isl_detect_mod_data` carries temporary state for modulo-pattern detection: the examined variable position, matching lower-bound inequality indexes, modulus factors `m` and `n`, and temporary integer `sum`.
- Constraint rows use the standard isl coefficient layout: constant column first, followed by parameters, input dimensions, output/set dimensions, and local variables/divs. Div definition rows carry a denominator/knownness slot plus an affine expression over dimensions and earlier/later divs.

## Control Flow

The dominant control-flow pattern is copy-on-write followed by row/space transformation:

1. Validate non-null input and dimension ranges with generated `check_type_range_templ.c` helpers or explicit checks.
2. Align or compare spaces and parameters when combining maps/sets.
3. Convert set wrappers to map/basic-map representation when possible.
4. Cow mutable objects with `isl_basic_map_cow` or `isl_map_cow`.
5. Rebuild or mutate coefficient arrays, often through `isl_dim_map` remapping.
6. Simplify, gauss-eliminate, drop redundant divs, finalize, or unmark caches/normalization depending on the operation.
7. On error, release all taken inputs and return `NULL`, `isl_bool_error`, `isl_size_error`, `isl_stat_error`, or `-1` according to API convention.

Map-level functions usually iterate over `map->p[i]`, apply the corresponding basic-map operation, and then update map-space metadata. Examples include `isl_map_drop`, `isl_map_project_out`, `isl_map_fix_val`, `isl_map_remove_divs`, `isl_map_insert_dims`, and `isl_map_move_dims`.

Binary operations expand over disjunct pairs. `isl_map_apply_range`, `isl_map_sum`, and `map_intersect_set` allocate a result with capacity `left->n * right->n`, then add pairwise basic-map results. Union concatenates disjuncts and conditionally preserves or clears `ISL_MAP_DISJOINT`.

Projection and div handling are the most complex flows:

- For rational basic maps, projection can call removal/Fourier-Motzkin style elimination directly.
- For integer basic maps, projected dimensions are moved to the last non-div columns, then converted into existentially quantified div rows by `insert_div_rows`.
- Divs that depend on removed variables are processed from the end; explicit bounds may be inserted before eliminating them.
- A special modulo-detection path sorts constraints, looks for paired inequalities matching nested modulo structure, and substitutes an affine modulo expression instead of simply removing divs.
- Unknown div computation sorts known divs ahead of unknowns, turns known dimensions into parameters, uses parametric integer programming/lexopt to compute explicit representations, then restores the original local-space shape.

Lexicographic optimization has two generated-template front ends. For a single disjunct, it delegates directly to basic-map lexopt. For multiple disjuncts, the map result is computed as a piecewise multi-affine object and converted back to a map to avoid excessive domain splitting.

## State And Data Effects

This chunk mutates in-memory isl objects, but it follows isl's ownership annotations:

- `__isl_take` inputs are consumed on both success and failure.
- `__isl_keep` inputs are borrowed and usually copied before mutation.
- `__isl_give` results transfer ownership to the caller.
- Reference counts govern sharing; non-final or single-reference objects may be mutated directly, while shared objects are duplicated before mutation.

Flags are important cached-state and invariant markers:

- Basic-map operations clear flags such as `ISL_BASIC_MAP_NO_REDUNDANT`, `ISL_BASIC_MAP_NO_IMPLICIT`, `ISL_BASIC_MAP_SORTED`, `ISL_BASIC_MAP_ALL_EQUALITIES`, `ISL_BASIC_MAP_NORMALIZED_DIVS`, and `ISL_BASIC_MAP_REDUCED_COEFFICIENTS` when constraints or dimensions change.
- Map operations clear `ISL_MAP_NORMALIZED` after structural changes and clear `ISL_MAP_DISJOINT` when operations may introduce overlapping disjuncts.
- Empty basic maps are canonicalized by `isl_basic_map_set_to_empty` to a single contradictory equality and no divs/inequalities.
- Rational status is stored in `ISL_BASIC_MAP_RATIONAL` on each basic map; mixed rational/integer disjuncts are rejected by `isl_map_is_rational`.

The code directly rewrites coefficient arrays in place. Dimension insert/move/drop functions maintain consistency between spaces and coefficient columns through `isl_dim_map`, `constraint_drop_vars`, `swap_vars`, and div-row remapping. Some helpers explicitly leave objects temporarily inconsistent, with comments assigning the responsibility for later space updates to the caller.

The map cache state is only two cached simple hull pointers in this chunk. `isl_map_cow` clears them on single-reference maps before mutation, and `isl_map_free` clears them before releasing the object.

## Dependencies

Direct includes and templates in this chunk pull in most of isl's internal infrastructure:

- Core object definitions: `isl_ctx_private.h`, `isl_map_private.h`, `isl_space_private.h`, `isl_local_space_private.h`, `isl_id_private.h`.
- Arithmetic and storage: `isl_blk.h`, `isl_seq.h`, `isl_mat_private.h`, `isl_vec_private.h`, `isl_val_private.h`.
- Constraint and affine machinery: `isl/constraint.h`, `isl_aff_private.h`, `isl_maybe_aff.h`, `isl_lp_private.h`, `isl_equalities.h`, `isl_sample.h`, `isl_tab.h`, `isl_morph.h`.
- Map/set public APIs: `isl/set.h`, `isl/map.h`, `isl/vec.h`.
- Utilities: `isl_reordering.h`, `isl_dim_map.h`, `isl_sort.h`, `isl_options_private.h`, `isl_printer_private.h`.
- Local generated or included implementation templates: `bset_to_bmap.c`, `bset_from_bmap.c`, `set_to_map.c`, `set_from_map.c`, `has_single_reference_templ.c`, `isl_check_named_params_templ.c`, `isl_align_params_bin_templ.c`, `isl_align_params_templ.c`, `check_type_range_templ.c`, `isl_project_out_all_params_templ.c`, `isl_project_out_param_templ.c`, `isl_map_bound_templ.c`, `isl_map_lexopt_templ.c`, `isl_copy_tuple_id_templ.c`, `isl_type_has_equal_space_bin_templ.c`, and `isl_type_check_equal_space_templ.c`.

Many called functions are implemented elsewhere in isl and are required for semantics:

- Simplification/finalization: `isl_basic_map_finalize`, `isl_basic_map_simplify`, `isl_basic_map_gauss`, `isl_basic_map_drop_redundant_divs`, `isl_basic_map_implicit_equalities`, `isl_basic_map_sort_constraints`, and `isl_basic_map_sort_divs`.
- Space manipulation: `isl_space_*` APIs for tuple identity, wrapping, products, domain/range extraction, dimensional moves, resets, and parameter conversion.
- Higher-level composition: `isl_map_intersect`, `map_intersect`, `isl_map_make_disjoint`, `isl_map_plain_is_equal`, `isl_map_plain_is_universe`, `isl_map_is_subset`, and product APIs that appear as calls before their definitions or beyond this range.
- Lexopt/PIP support: `basic_map_partial_lexopt`, `basic_map_partial_lexopt_pw_multi_aff`, `isl_basic_map_lexopt`, `isl_basic_map_lexopt_pw_multi_aff`, and affine/pw-aff conversion routines.

## Risks And Invariants

- Column layout is a hard invariant. Every constraint and div row assumes constant, parameter, input, output/set, and div columns in the exact offsets computed by `pos`, `isl_basic_map_var_offset`, and `isl_basic_map_offset`.
- Space and coefficient arrays must change together. Helpers such as `insert_div_rows` and `move_last` deliberately create temporary mismatches; callers must restore the corresponding space before exposing/finalizing the object.
- Reference counts and final flags control mutation safety. Mutating a shared object without COW would corrupt other owners; duplicating non-final basic maps finalizes them before sharing.
- Error unwinding is manual and ownership-sensitive. Many functions take ownership of multiple objects and use `goto error`; missing a free would leak, while freeing a borrowed object would be unsafe.
- Flag maintenance is semantically significant. Failing to clear sorted/redundant/implicit/normalized flags after row rewrites could make later simplification or equality checks trust stale invariants.
- Empty and universe fast paths rely on "plain" predicates that do not always perform full semantic reasoning. Callers must distinguish obvious-state checks from expensive exact checks.
- Div knownness is recursive. A div with a nonzero denominator can still be semantically unknown if its expression depends on an unknown div.
- The modulo substitution path depends on sorted constraints and paired-constraint adjacency assumptions. Any change to constraint sorting/comparison can affect detection.
- Lexopt over multiple disjuncts relies on unioning piecewise multi-affine results to avoid disjunct blowup. Reverting to map-only union logic could regress performance sharply.
- Several public wrappers return set pointers through map functions because the C structs are layout-compatible. This is intentional but fragile for future type-structure changes.
- The chunk boundary cuts through `isl_basic_set_check_equal_space`; its complete behavior cannot be confirmed from this slice alone.

## Unresolved Cross-Chunk References

- The file continues after line 9846. The visible range ends inside `isl_basic_set_check_equal_space`, after the first argument to `isl_basic_map_check_equal_space`; the second argument and return statement completion are outside the assigned chunk.
- Exact semantic equality and universe predicates for maps/basic maps continue beyond this range, including `isl_map_is_equal`, plain/universe checks, normalization, ordering of divs, and duplicate removal.
- Many operations in this chunk call functions defined later in the same source file, outside this chunk, such as later exact subset/equality helpers, normalization helpers, product/factor APIs, and intersection helpers.
- Template expansions hide concrete function bodies. The report identifies included templates, but the generated functions' full bodies are not visible in `isl_map.c` without expanding the included template files.
- Several core algorithms are delegated to other isl files: Gaussian elimination, redundancy removal, Fourier-Motzkin elimination, tabulation, lexopt/PIP, affine construction, space products, and morph/compression utilities.
- The included conversion files establish the exact cast/wrapper details for set-map aliases, but their full contents are outside this source path's line range.
