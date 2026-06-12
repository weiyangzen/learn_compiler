# Chunk Research: chunk_9a751ac8934b_0002

Source path: `sources/llvm-project/polly/lib/External/isl/isl_map.c`
Line range: 9847-16004

## Scope

This chunk is the final large segment of `isl_map.c`. It starts in the equality/space-checking area after `isl_basic_set_check_equal_space`, includes generated type-template inclusions for map space checks, and then implements a broad set of map/basic-map/set operations: equality and subset predicates, universe and emptiness tests, div ordering/alignment, fixed-value detection, normalization and hashing, product/factor transformations, wrapping/flattening/parameter realignment, binding and unbinding parameters, matrix extraction/construction, nested-space zip/curry/uncurry, order/equality constraints, multi-affine and piecewise preimage substitution, output div/mod expression recovery, div-expression comparison, outward tightening, and final linear dimension transforms.

The range ends exactly at the end of file with `isl_basic_set_transform_dims`, so there are no trailing source lines outside this chunk for this file.

## APIs And Entry Points

- Space/equality wrappers: `isl_set_has_equal_space`, `isl_set_basic_set_check_equal_space`, `isl_map_is_equal`, `isl_basic_map_is_strict_subset`, `isl_map_is_strict_subset`, `isl_set_is_strict_subset`.
- Universe/emptiness APIs: `isl_basic_map_plain_is_universe`, `isl_basic_map_is_universe`, set wrappers, `isl_map_plain_is_universe`, `isl_basic_map_is_empty`, `isl_basic_map_plain_is_empty`, `isl_basic_map_plain_is_non_empty`, `isl_basic_set_is_empty`, `isl_map_remove_empty_parts`.
- Div-local-variable APIs: `isl_basic_map_order_divs`, `isl_map_order_divs`, `isl_basic_set_sort_divs`, `isl_basic_map_expand_divs`, `isl_basic_map_align_divs`, `isl_map_align_divs_internal`, `isl_map_align_divs`, `isl_set_align_divs`, and list-alignment helpers.
- Set/map relation predicates: `isl_basic_set_compare_at`, `isl_basic_set_follows_at`, `isl_set_follows_at`, fixed-dimension predicates and value extraction, boundedness checks, sign checks, single-valued/injective/bijective/identity/translation/box/wrapping predicates.
- Normalization and representation APIs: `isl_basic_map_sort_constraints`, `isl_basic_map_normalize`, `isl_map_remove_obvious_duplicates`, `isl_map_normalize`, plain comparison/equality, list extraction, list intersection/union, hash functions, counts, foreach/every callbacks, lift and size helpers.
- Product/factor APIs: basic/map product, flat product, domain/range product, flat domain/range product, set product, and factor functions that project wrapped product components back out.
- Space transformation APIs: wrap/unwrap, reset, flatten, realign, parameter alignment, drop unused params via included templates, bind/unbind params, insert domain, zip/curry/range-curry/uncurry checks and transforms.
- Constraint and matrix APIs: equality/opposition/order constraints, equalities/inequalities matrix extraction, construction from constraint matrices, div retrieval, substitution, output upper-bound extraction, div-expression comparison, div constant mutation, outward tightening, and dimension matrix transforms.
- Preimage APIs: `isl_basic_map_preimage_multi_aff`, basic set/domain/range wrappers, map/set `multi_aff` preimages, piecewise multi-affine preimages, and `multi_pw_aff` preimages.
- Output expression recovery APIs: `isl_basic_map_output_defining_equality`, `isl_basic_map_find_output_upper_div_constraint`, `isl_basic_map_try_find_output_mod`, `isl_basic_map_try_find_output_div_mod`, and `isl_basic_map_try_find_any_output_div_mod`.

Most `isl_set` and `isl_basic_set` functions are thin wrappers over map/basic-map implementations using `set_to_map`, `bset_to_bmap`, `set_from_map`, and `bset_from_bmap`.

## Control Flow

Equality checking first tries cheap normalized/plain equality and falls back to aligned-parameter subset checks in both directions. Strict subset checks similarly test one subset relation and negate the reverse subset result.

Universe detection is layered. A basic map with no equality or inequality constraints is plainly universe. Otherwise, if it has no local variables, it is not universe. If all constraints involve divs, it constructs an explicit universe in the same space and checks whether that universe is a subset of the candidate.

Emptiness relies on flags and cached samples before expensive sampling. Rational basic maps are copied and redundancy-reduced, while integral maps invalidate the cached sample, convert through an underlying set, call `isl_basic_set_sample_vec`, store the new sample, and set the empty flag when the sample has size zero.

Div ordering and alignment build a dependency order among local variables. `isl_basic_map_order_divs` swaps later dependencies earlier and rejects self-dependent divs. Alignment copies missing known div definitions from a source basic map, adds div constraints for copied divs, inserts unknown unconstrained divs when needed, swaps into the source order, and reorders remaining divs. Map-level alignment computes divs, orders them, aligns the first basic map against the rest, then aligns all other basic maps back to the first.

Normalization sorts inequality constraints by last nonzero variable and coefficient shape, removes redundant constraints, sorts basic maps, and deletes exact duplicate basic maps. Plain equality copies and normalizes both inputs, then compares spaces and all normalized parts.

Product operations construct new spaces and `isl_dim_map` mappings, copy constraints from each operand into a combined result, simplify, and finalize. Map-level products iterate the Cartesian product of basic-map parts and optionally remove obvious duplicates for domain/range products.

Factor operations require wrapped domain/range product spaces, compute the result space with an `isl_space_factor_*` helper, project out unwanted dimensions, and reset the map space.

Realignment and parameter alignment build reorderings and dimension maps, then reallocate each basic map in the new space, copy constraints through the map, run Gaussian elimination, finalize, and clear normalized/sorted flags as needed.

Preimage substitution is the most complex flow. Basic-map preimage aligns divs in the `isl_multi_aff`, verifies the transformed range matches the selected domain/range of the basic map, allocates a result with enough local variables for `ma` divs, original divs, and possible stride divs, copies `ma` div definitions, rewrites every equality/inequality/div through `isl_seq_preimage`, adds stride constraints for non-rational maps when affine components have denominators, simplifies, and finalizes. Map-level preimage aligns parameters if necessary, applies the basic-map operation to each part, resets the map space, and clears disjoint/normalized flags. Piecewise variants union the preimage of each piece after intersecting with the piece domain/range; empty piecewise maps produce an empty map in the substituted space.

Output div/mod recovery scans sorted constraints for recognizable patterns. It first detects defining equalities for outputs, including modulo cases involving one output-dependent div and paired bounds. Later routines search inequality pairs that define `x = floor((e + c) / m)` or modulo expressions, construct `isl_aff` expressions on wrapped spaces, prune unusable unknown divs, then unwrap/project the expression back to input-parameter space.

## State And Data Effects

- Functions follow ISL ownership conventions: `__isl_take` inputs are consumed and freed on error, `__isl_keep` inputs are borrowed, and `__isl_give` returns transfer ownership.
- Many mutating operations use copy-on-write (`isl_basic_map_cow`, `isl_map_cow`, `isl_basic_set_cow`) before changing arrays or spaces.
- Basic-map mutable state includes `dim`, `n_eq`, `n_ineq`, `n_div`, `eq`, `ineq`, `div`, `sample`, `extra`, and flag bits such as `EMPTY`, `RATIONAL`, `SORTED`, `FINAL`, `NORMALIZED_DIVS`, and `REDUCED_COEFFICIENTS`.
- Map mutable state includes `dim`, basic-map array `p`, part count `n`, and flags such as `NORMALIZED` and `DISJOINT`.
- Cache-sensitive operations explicitly clear or invalidate flags after transformations. Examples include unmarking normalized maps after div alignment/realignment, clearing sorted/normalized-div/reduced-coefficient flags after dimension transforms, and clearing disjoint/normalized state after multi-aff preimage.
- Space-changing operations transfer or replace `isl_space` objects using take/restore/reset helpers and must keep each basic part's space consistent with the parent map/set space.
- Preimage operations introduce new local variables and constraints, especially stride variables for non-rational maps with affine denominators.
- `is_internal` uses `ctx->normalize_gcd` as a temporary `isl_int` accumulator for inner products, which is shared context scratch state.

## Dependencies

- Relies on earlier same-file helpers outside this chunk for allocation, copy/free, offsets, range checks, adding/dropping constraints/divs, intersect/union/apply/reverse/project/reset-space, wrappers between set/map and basic-set/basic-map, parameter alignment binary helpers, and `isl_map_transform`.
- Uses generated template inclusions: `isl_type_has_equal_space_bin_templ.c`, `isl_type_check_equal_space_templ.c`, `isl_type_has_space_templ.c`, and `isl_drop_unused_params_templ.c`.
- Depends on ISL core types and helpers from other files: `isl_space`, `isl_reordering`, `isl_dim_map`, `isl_mat`, `isl_vec`, `isl_val`, `isl_aff`, `isl_multi_aff`, `isl_pw_multi_aff`, `isl_multi_pw_aff`, `isl_constraint`, `isl_local_space`, `isl_basic_map_list`, `isl_basic_set_list`, and `isl_set_list`.
- Uses sequence/integer utilities such as `isl_seq_*`, `isl_int_*`, `isl_hash_*`, `isl_sort`, `qsort`, and `isl_die`.
- Uses solver/tableau functionality in `isl_basic_map_solve_lp`, `isl_tab_from_basic_set`, `isl_tab_add_ineq`, `isl_tab_snap`, and `isl_tab_rollback`.
- Uses simplification/finalization algorithms from elsewhere: `isl_basic_map_remove_redundancies`, `isl_basic_map_simplify`, `isl_basic_map_gauss`, `isl_basic_map_finalize`, and `isl_basic_set_finalize`.
- Output div/mod recovery depends on earlier chunk helpers including `extract_bound_from_constraint`, `find_earlier_constraint_in_pair`, `find_later_constraint_in_pair`, `div_involves_vars`, `extract_aff`, and lower-bound extraction helpers.

## Risks And Invariants

- Div ordering assumes known div definitions form an acyclic dependency graph; self-dependency triggers an internal error, while more complex cycles rely on swap/retry behavior and later finalization.
- Div alignment intentionally leaves redundant divs and unfinalized state; callers must not assume the result has been simplified or normalized.
- Many functions use `int` loop indexes against `isl_size` counts. Negative `isl_size` errors are usually checked before loops, but truncation would be a risk for pathologically huge objects.
- `isl_basic_map_is_empty` mutates the borrowed `bmap` by clearing/storing `sample` and setting `EMPTY`, even though the API takes `__isl_keep`; callers must tolerate cache mutation.
- `isl_map_plain_is_universe` returns true if any basic map is plainly universe, which is correct for a union representation but easy to misread as an all-parts check.
- Hash functions normalize copies and return `0` on allocation/dimension failure, so `0` is both a possible hash value and an error sentinel.
- Product and preimage allocation sizes are derived from operand part counts, div counts, and stride counts; large inputs can expand quadratically for map products or linearly per piece for piecewise preimage.
- Parameter alignment requires named parameters when spaces are not already aligned. Unnamed unaligned parameters are rejected.
- Space transforms like wrap/unwrap/flatten/curry/zip mostly change interpretation and dimensions, not constraint coefficients, except `zip` swaps variable blocks. The space and coefficient order must remain exactly synchronized.
- Matrix extraction/construction uses caller-specified dimension-type order. Passing a different order changes column interpretation without additional semantic validation.
- `isl_basic_map_from_constraint_matrices` treats extra matrix columns beyond `1 + dim` as unknown local variables by allocating divs with zero denominators.
- Output div/mod recognizers depend on sorted constraints and exact syntactic coefficient patterns. Semantically equivalent but differently represented constraints may not be recognized.
- `isl_basic_map_set_div_expr_constant_num_si_inplace` is deliberately in-place and trusts the caller that changing a div constant numerator preserves meaning; misuse can silently corrupt representation semantics.
- `isl_basic_set_tighten_outward` changes inequality constants based on a supplied interior point. If the point is not actually interior to the intended superset, disjointification/tightening may exclude valid points.
- `isl_basic_map_transform_dims` requires a square matrix whose row count fits the selected dimension range and clears normalization-related flags after coefficient transformation.

## Unresolved Cross-Chunk References

- The chunk starts after a function body from the previous range; the exact preceding `isl_basic_set_check_equal_space` wrapper context is outside this chunk.
- Core representation definitions for `isl_basic_map`, `isl_map`, flags, and ownership macros are in headers and earlier source, not in this chunk.
- Allocation, simplification, finalization, intersection/union, projection, and apply-range implementations are outside this range, so this chunk's higher-level behavior depends on those algorithms.
- Several helpers used by output div/mod recovery are defined earlier in `isl_map.c`; their exact edge cases must be read in prior chunks to fully validate pattern detection.
- Preimage coefficient rewriting is delegated to `isl_seq_preimage`; this chunk documents how it is called but not the arithmetic implementation.
- Template-generated functions included in this range expand from external template files; their exact generated bodies are not visible in this source slice.
