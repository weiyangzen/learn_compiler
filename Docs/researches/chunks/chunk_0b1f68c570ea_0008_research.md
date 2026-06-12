# Chunk Research: chunk_0b1f68c570ea_0008

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 39643-46354

## Scope

This chunk is a generated C++ implementation slice of ISL's typed C++ wrapper layer. It defines template method bodies for `isl::typed` wrapper classes, mostly by forwarding to an untyped `isl::*` base method and wrapping the returned object in a statically typed `typed::*` result.

The chunk starts in the tail of `typed::pw_multi_aff<pair<Domain2, Range2>, Range>` `union_add` overloads, then covers:

- `typed::pw_multi_aff<Domain, pair<Range, Range2>>` and `typed::pw_multi_aff<pair<T1, T2>, pair<Range, Range2>>`.
- `typed::pw_multi_aff_list<Domain>` and `typed::pw_multi_aff_list<Domain, Range>`.
- `typed::set<>`, `typed::set<Domain>`, and `typed::set<pair<Domain, Range>>`.
- `typed::set_list<>` and `typed::set_list<Domain>`.
- `typed::space<>`, `typed::space<Domain>`, `typed::space<Domain, Range>`, `typed::space<pair<Domain, Range>>`, `typed::space<pair<Domain, Range>, Range2>`, `typed::space<Domain, pair<Range, Range2>>`, and `typed::space<pair<T1, T2>, pair<Range, Range2>>`.
- `typed::union_map<Domain, Range>`, `typed::union_map<pair<Domain, Range>, Range2>`, `typed::union_map<Domain, Domain>`, and the first part of `typed::union_map<Domain, pair<Range, Range2>>`.

The line range ends immediately after `union_map<Domain, pair<Range, Range2>>::intersect_range(const typed::union_set<pair<Range, Range2>> &)` and before the body of the next `intersect_range_wrapped_domain` overload is complete.

## APIs Defined

The visible public API surface is a large set of inline/template wrapper methods. The method families are mechanically repeated across typed shape variants:

- `pw_multi_aff` arithmetic and conversion: `add`, `sub`, `union_add`, `add_constant`, `scale`, `scale_down`, `neg`, `max`, `min`, `product`, `range_product`, `pullback`, `apply`, `as_map`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_union_map`, `to_multi_pw_aff`, and `to_union_pw_multi_aff`.
- `pw_multi_aff` domain/range manipulation: `domain`, `intersect_domain`, `subtract_domain`, `bind`, `bind_domain`, `bind_domain_wrapped_domain`, `domain_reverse`, `range_factor_domain`, `range_factor_range`, `extract_pw_multi_aff`, `gist`, `gist_params`, `intersect_params`, `space`, `list`, `pw_multi_aff_list`, and `set_at`.
- `pw_multi_aff_list` list APIs: constructors from context, element, and string; `add`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`.
- `set` APIs: constructors from `basic_set`, `point`, and string; `apply`, `as_pw_multi_aff`, `as_set`, `bind`, `coalesce`, `detect_equalities`, `drop_unused_params`, `every_set`, `extract_set`, `foreach_basic_set`, `foreach_point`, `foreach_set`, `gist`, `gist_params`, `indicator_function`, `intersect`, `intersect_params`, `lattice_tile`, `lexmax`, `lexmin`, `lexmax_pw_multi_aff`, `lexmin_pw_multi_aff`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`, `params`, `plain_multi_val_if_fixed`, `preimage`, `product`, `project_out_*`, `pw_aff_on_domain`, `pw_multi_aff_on_domain`, `set_list`, `simple_fixed_box_hull`, `space`, `subtract`, `to_union_set`, `translation`, `unbind_params`, `unbind_params_insert_domain`, `unite`, `universe`, `unwrap`, and `wrapped_reverse`.
- `set_list` list APIs: constructors, `add`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`.
- `space` construction and typed shape APIs: tuple creation (`add_named_tuple`, `add_unnamed_tuple`, `set_domain_tuple`, `set_range_tuple`), parameter handling (`add_param`, `drop_all_params`, `params`), domain/range projections, products, reverse/curry/uncurry/wrap/flatten transforms, universe builders, identity/zero builders, and factories for `aff`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, and `multi_val`.
- `union_map` APIs: constructors from `basic_map`, `map`, and string; `apply_domain`, `apply_range`, `as_map`, `as_multi_union_pw_aff`, `as_union_pw_multi_aff`, `bind_range`, `coalesce`, `curry`, `detect_equalities`, `domain`, `domain_factor_*`, `domain_map`, `domain_product`, `domain_reverse`, `drop_unused_params`, `empty`, `eq_at`, `every_map`, `extract_map`, `foreach_map`, `gist`, `gist_domain`, `gist_params`, `intersect`, `intersect_domain`, `intersect_domain_wrapped_domain`, `intersect_params`, `intersect_range`, `lexmax`, `lexmin`, `map_list`, `params`, `preimage_domain`, `preimage_range`, `product`, `project_out_*`, `range`, `range_map`, `range_product`, `reverse`, `space`, `subtract`, `subtract_domain`, `subtract_range`, `unite`, `universe`, and `wrap`.

Most functions have the same shape:

1. Call an untyped base wrapper, such as `isl::set::intersect(set2)` or `isl::union_map::apply_range(umap2)`.
2. Store the result in `auto res`.
3. Return a corresponding typed wrapper constructed from `res`.

Constructors are similarly thin and delegate directly to the base wrapper, for example `: isl::set(ctx, str)` or `: isl::union_map(map)`.

## Control Flow

There is almost no branch-level control flow in this chunk. The wrappers are straight-line functions whose runtime behavior is controlled by the called ISL base method.

The only chunk-local callback control flow appears in list/set/union-map traversal helpers:

- `pw_multi_aff_list::foreach` and `foreach_scc` convert raw `isl::pw_multi_aff` or `isl::pw_multi_aff_list` callback arguments into typed wrappers before invoking user-provided `std::function` callbacks.
- `set::every_set`, `foreach_basic_set`, `foreach_point`, and `foreach_set` wrap raw `isl::set`, `isl::basic_set`, or `isl::point` callback arguments.
- `set_list::foreach` and `foreach_scc` wrap list elements and strongly connected component lists.
- `union_map::every_map` and `foreach_map` wrap raw `isl::map` callback arguments.

The callbacks capture by reference (`[&]`) and immediately forward into the user callback. Any early termination or traversal ordering is delegated to ISL's underlying `every_*`, `foreach_*`, and `foreach_scc` implementations.

## State And Data Effects

The chunk does not introduce independent mutable state. It relies on the value semantics and reference-counted handle behavior of the underlying ISL C++ wrappers.

Observable state effects are inherited from ISL operations:

- Transforming affine expressions, maps, sets, spaces, and union maps returns new typed wrapper objects around underlying ISL objects.
- Methods such as `coalesce`, `detect_equalities`, `gist`, `intersect`, `subtract`, `unite`, `product`, and `project_out_*` may canonicalize or transform underlying ISL objects, but the wrapper layer itself only preserves type-level domain/range information.
- Static builders such as `set::universe`, `space::unit`, and `union_map::empty` create new wrapper objects from context or space inputs.
- Callback methods do not store callbacks; they synchronously adapt and forward them to ISL traversal methods.

The important typed-state invariant is that each return type encodes the domain/range shape implied by the operation. Examples include `space<Domain, Range>::wrap()` returning `space<pair<Domain, Range>>`, `union_map<Domain, Range>::reverse()` returning `union_map<Range, Domain>`, and `pw_multi_aff<Domain, pair<Range, Range2>>::range_factor_range()` returning `pw_multi_aff<Domain, Range2>`.

## Dependencies

This chunk depends on declarations and base wrapper definitions elsewhere in `typed_cpp.h` and the included ISL C++ headers:

- Typed wrapper classes and aliases: `typed::pw_multi_aff`, `typed::multi_pw_aff`, `typed::multi_union_pw_aff`, `typed::union_pw_multi_aff`, `typed::pw_aff`, `typed::union_pw_aff`, `typed::set`, `typed::basic_set`, `typed::point`, `typed::set_list`, `typed::space`, `typed::map`, `typed::basic_map`, `typed::union_map`, `typed::union_set`, `typed::multi_aff`, `typed::multi_id`, `typed::multi_val`, `typed::id`, `typed::id_list`, `typed::aff`, list wrappers, and `typed::fixed_box`.
- Type markers and shape combinators: `Anonymous` and `pair<...>`.
- Base C++ wrappers in namespace `isl`: `isl::pw_multi_aff`, `isl::pw_multi_aff_list`, `isl::set`, `isl::set_list`, `isl::space`, `isl::union_map`, and related object wrappers passed through callbacks.
- Standard library types: `std::string` and `std::function`.
- ISL context handling through `isl::ctx`.

Because this is a generated implementation header, declarations for these exact overloads must appear earlier in the file. The chunk only supplies definitions; it does not show class definitions, conversion constructors from raw `isl::*` handles, or ownership mechanics.

## Risks And Invariants

- Return-type correctness is the main local invariant. The bodies are simple, so most defects would be generator/type-shape defects such as returning `typed::union_map<Domain, Range>` when the operation actually produces `typed::union_map<Range, Domain>`.
- Overload families must stay aligned with ISL base API semantics. For example, `gist` against a `union_set` returns a `union_*` wrapper in some cases, while `gist` against a plain `set` returns a non-union wrapper.
- Pair reshaping is dense and easy to get wrong by hand. Methods such as `curry`, `uncurry`, `wrap`, `domain_reverse`, `range_reverse`, `domain_factor_domain`, `domain_factor_range`, `range_factor_domain`, and `range_factor_range` encode nested `pair` structure in their return types.
- Callback adapters capture by reference. They are safe for synchronous ISL traversal, but would be unsafe if an underlying API stored the lambda beyond the call. The wrapper assumes ISL calls the callback during the invoked method.
- Some `set_at` overloads intentionally accept `Anonymous`-typed elements, such as `pw_multi_aff_list<Domain>::set_at(int, const typed::pw_multi_aff<Anonymous> &)`. These are likely generated to match element-position replacement semantics, but they are worth cross-checking against declarations if type mismatches are suspected.
- Constructors from `isl::ctx` and `std::string` delegate parsing to ISL. Bad strings or incompatible spaces are not validated in this layer beyond whatever the base wrapper reports.
- The implementation is header/template heavy. Any signature mismatch with declarations in earlier chunks can surface as compile errors only at instantiation sites.

## Unresolved Cross-Chunk References

- Lines before 39643 contain the start of `typed::pw_multi_aff<pair<Domain2, Range2>, Range>` method definitions. This chunk begins after earlier `sub`, `subtract_domain`, and conversion overloads for that specialization.
- The declarations for every method defined here are outside this slice, earlier in `typed_cpp.h`.
- Raw-handle constructors used by expressions like `typed::set<Domain>(res)` and `typed::union_map<Domain, Range>(res)` are not visible in this chunk.
- The base `isl::*` wrapper implementations and underlying C API calls are outside this file slice, so operation semantics are inferred from method names and typed return shapes.
- Lines after 46354 continue `typed::union_map<Domain, pair<Range, Range2>>`, starting with `intersect_range_wrapped_domain` overloads and likely completing the rest of the same `union_map` method family.
- File-level includes, namespace openings, helper aliases, include guards, and any generated footer are outside this chunk.
