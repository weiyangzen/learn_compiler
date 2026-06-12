# Chunk Research: chunk_729397bfd55d_0003

Source: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 8609-13088

## Scope

This chunk is a generated typed C++ wrapper section for isl C++ objects. It contains template specializations and declarations for `typed::pw_multi_aff`, `typed::pw_multi_aff_list`, `typed::set`, `typed::set_list`, `typed::space`, `typed::union_map`, `typed::union_pw_aff`, `typed::union_pw_aff_list`, and the beginning of `typed::union_pw_multi_aff<Domain>`. The chunk starts in the middle of a `pw_multi_aff` specialization and ends in the middle of `union_pw_multi_aff<Domain>`.

The wrappers all publicly inherit the corresponding untyped isl C++ wrapper (`isl::pw_multi_aff`, `isl::set`, `isl::space`, `isl::union_map`, etc.) and expose type-directed overloads whose return types encode domain/range shape at compile time.

## APIs

### `pw_multi_aff` and `pw_multi_aff_list`

Lines 8609-9214 cover the tail of `pw_multi_aff<pair<Domain2, Range2>, Range>`, plus complete specializations for `pw_multi_aff<Domain, pair<Range, Range2>>` and `pw_multi_aff<pair<T1, T2>, pair<Range, Range2>>`.

Visible API families include:

- Construction from matching or covariant typed wrappers using `std::enable_if<std::is_base_of<...>>`, private construction from `isl::pw_multi_aff`, and `static from(const isl::pw_multi_aff &)`.
- Implicit conversion constructors from `typed::multi_aff` and `typed::pw_aff`; string parsing constructors from `isl::ctx` and `std::string`.
- Arithmetic and union arithmetic: `add`, `sub`, `union_add`, `add_constant`, `scale`, `scale_down`, `neg`, `min`, `max`, `min_multi_val`, `max_multi_val`.
- Conversion and extraction: `as_map`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`, `to_multi_pw_aff`, `to_union_pw_multi_aff`, `extract_pw_multi_aff`, `space`, `domain`, `list`, and `pw_multi_aff_list`.
- Domain/range manipulation: `bind`, `bind_domain`, `bind_domain_wrapped_domain`, `domain_reverse`, `intersect_domain`, `intersect_domain_wrapped_domain`, `subtract_domain`, `preimage_domain_wrapped_domain`, `pullback`, `product`, `range_product`, and range factorization for pair ranges.
- Element access/update: `at`, `set_at`, and `set_range_tuple`.

Lines 9215-9399 define `pw_multi_aff_list<Domain>` and `pw_multi_aff_list<Domain, Range>`, wrappers over `isl::pw_multi_aff_list`. They provide list construction, `add` overloads accepting `pw_multi_aff`, `multi_aff`, or `pw_aff`, indexed `at`, `drop`, `foreach`, `foreach_scc`, and typed `set_at`.

### `set` and `set_list`

Lines 9400-9927 define `set<>`, `set<Domain>`, and `set<pair<Domain, Range>>`.

The untyped `set<>` specialization mainly models parameter-only sets and deletes many tuple/domain/range operations. The typed specializations add operations over domain spaces:

- Construction from `basic_set`, `point`, string, and raw `isl::set` through `from`.
- Application to maps: `apply(map/basic_map/union_map)`.
- Normalization and simplification: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_params`, parameter projection, and equality extraction.
- Traversal callbacks: `every_set`, `foreach_basic_set`, `foreach_point`, `foreach_set`.
- Set operations: `intersect`, `subtract`, `unite`, `to_union_set`, `universe`.
- Optimization and bounds: `lexmax`, `lexmin`, `lexmax_pw_multi_aff`, `lexmin_pw_multi_aff`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`, fixed-box hull queries.
- Conversion helpers: `as_pw_multi_aff`, `as_set`, `bind`, `identity`, `insert_domain`, `params`, `plain_multi_val_if_fixed`, `preimage`, `product`, `pw_aff_on_domain`, `pw_multi_aff_on_domain`, `translation`, `unbind_params_insert_domain`, `unwrap`, `wrapped_reverse`.

Lines 9928-10106 define `set_list<>` and `set_list<Domain>`, wrapping `isl::set_list`. The typed list supports construction, `add` overloads for `set/basic_set/point`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`; the parameter-only specialization deletes indexed access/update.

### `space`

Lines 10107-11059 define `space<>`, `space<Domain>`, `space<Domain, Range>`, `space<pair<Domain, Range>>`, `space<pair<Domain, Range>, Range2>`, `space<Domain, pair<Range, Range2>>`, and `space<pair<T1, T2>, pair<Range, Range2>>`.

The API is a typed facade over `isl::space` for constructing, transforming, and querying set/map spaces:

- Construction from `ctx`/string, raw `isl::space`, and covariant typed `space` wrappers.
- Tuple and parameter mutation through `add_param`, `add_named_tuple`, `add_unnamed_tuple`, `set_domain_tuple`, and `set_range_tuple` where meaningful for the specialization.
- Space transformations: `domain`, `range`, `params`, `product`, `reverse`, `curry`, `uncurry`, `wrap`, `unwrap`, `domain_reverse`, `range_reverse`, `flatten_domain`, `flatten_range`, `drop_all_params`.
- Constructors for typed objects on a space: `multi_aff`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `multi_id`, `param_aff_on_domain`, `multi_aff_on_domain`.
- Canonical maps and zero values: `domain_map_multi_aff`, `domain_map_pw_multi_aff`, `range_map_multi_aff`, `range_map_pw_multi_aff`, `identity_*_on_domain`, `universe_map`, `universe_set`, `zero_aff_on_domain`, `zero_multi_aff`, `zero_multi_pw_aff`, `zero_multi_union_pw_aff`, and `zero_multi_val`.

Specializations use `= delete` heavily to prevent invalid operations, such as treating parameter-only spaces as maps, constructing set universes from map spaces, or manipulating tuple ids on wrapped/paired shapes that cannot be represented by the requested type.

### `union_map`

Lines 11060-12338 define several `union_map` specializations:

- `union_map<Domain, Range>`
- `union_map<pair<Domain, Range>, Range2>`
- `union_map<Domain, Domain>`
- `union_map<Domain, pair<Range, Range2>>`
- `union_map<pair<T1, T2>, pair<T1, T2>>`
- `union_map<pair<T1, T2>, pair<Range, Range2>>`

The API covers:

- Construction from `basic_map`, `map`, string, raw `isl::union_map`, and covariant typed wrappers.
- Composition via `apply_domain` and `apply_range`.
- Conversion to `map`, `multi_union_pw_aff`, and `union_pw_multi_aff`.
- Domain/range operations: `domain`, `range`, `bind_range`, `intersect_domain`, `intersect_range`, `subtract_domain`, `subtract_range`, `gist_domain`, range/domain factorization, domain/range products, domain/range maps, reverse, curry/uncurry/wrap.
- Set-like operations over maps: `coalesce`, `detect_equalities`, `drop_unused_params`, `empty`, `every_map`, `foreach_map`, `extract_map`, `gist`, `gist_params`, `intersect`, `lexmax`, `lexmin`, `project_out_*`, `subtract`, `unite`, `universe`.
- Preimage and product overloads for `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, `union_pw_multi_aff`, `basic_map`, `map`, and `union_map`.

The equal-domain specialization `union_map<Domain, Domain>` enables `deltas` and typed `eq_at` overloads. Pair-domain and pair-range specializations enable `domain_reverse`, `range_reverse`, `domain_factor_*`, `range_factor_*`, `curry`, and `uncurry` where the pair structure makes those transformations typeable.

### `union_pw_aff` and `union_pw_aff_list`

Lines 12339-12806 define `union_pw_aff<Anonymous>`, `union_pw_aff<Domain, Anonymous>`, and `union_pw_aff<pair<Domain, Domain2>, Anonymous>`.

Visible API families include:

- Construction from `aff`, `pw_aff`, string, raw `isl::union_pw_aff`, and covariant typed wrappers.
- Arithmetic and union arithmetic: `add`, `sub`, `union_add`, `neg`, `scale`, `scale_down`.
- Conversion and decomposition: `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`, `at`, `list`, `pw_multi_aff_list`, `space`, `extract_pw_multi_aff`.
- Domain binding and filtering: `bind`, `domain`, `gist`, `gist_params`, `intersect_domain`, `intersect_domain_wrapped_domain`, `intersect_params`, `subtract_domain`, `drop_unused_params`, `coalesce`.
- Composition and type reshaping: `apply`, `pullback`, `preimage_domain_wrapped_domain`, `range_product`, and `set_range_tuple`.

Lines 12807-12980 define `union_pw_aff_list<Anonymous>` and `union_pw_aff_list<Domain, Anonymous>`, wrapping `isl::union_pw_aff_list` with construction, `add`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`.

### `union_pw_multi_aff`

Lines 12981-13088 begin `union_pw_multi_aff<Domain>`. The visible portion declares construction from `multi_aff<Domain>`, `pw_multi_aff<Domain>`, and `union_pw_aff<Domain>`, plus `add`, `apply`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `coalesce`, `domain`, `drop_unused_params`, `empty`, `extract_pw_multi_aff`, `gist`, and deleted domain-intersection variants for the parameter-only domain shape.

## Control Flow

This chunk has almost no runtime control flow. Most methods are declarations only, and their behavior is implemented later in the same generated header or in included isl C++ wrapper definitions. The only visible executable bodies are thin constructors and `from` factories that forward an existing raw isl wrapper to the base class.

Compile-time control flow is central:

- `std::enable_if` and `std::is_base_of` constrain covariant conversions between typed wrappers.
- Private raw-base constructors limit direct construction from untyped isl wrappers to friends and `from` factories.
- `= delete` selectively removes methods whose typed shape would be ambiguous or invalid.
- Template return types encode how each operation transforms domain/range structure, especially for `pair<...>` domains/ranges.

Callback APIs (`foreach`, `foreach_scc`, `foreach_map`, `foreach_set`, `every_map`, `every_set`) are declared here but their callback invocation logic is outside this chunk.

## State

The wrappers introduce no visible data members. Object state is inherited from the underlying isl C++ wrapper base, which owns or references the corresponding isl object handle. Type parameters (`Domain`, `Range`, `Anonymous`, `pair<...>`) are compile-time state only and guide overload selection, return types, and deleted operations.

The repeated friend declarations allow all typed wrapper specializations to access private raw-base constructors. This is necessary because many operations need to wrap an untyped isl result in a typed facade without exposing arbitrary untyped construction to users.

## Dependencies

This chunk depends on:

- isl C++ wrapper classes: `isl::pw_multi_aff`, `isl::pw_multi_aff_list`, `isl::set`, `isl::set_list`, `isl::space`, `isl::union_map`, `isl::union_pw_aff`, `isl::union_pw_aff_list`, and `isl::union_pw_multi_aff`.
- Typed wrapper templates declared elsewhere in `typed_cpp.h`: `aff`, `aff_list`, `basic_map`, `basic_set`, `fixed_box`, `id`, `id_list`, `map`, `map_list`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `point`, `pw_aff`, `pw_aff_list`, `pw_multi_aff`, `pw_multi_aff_list`, `set`, `set_list`, `space`, `union_map`, `union_pw_aff`, `union_pw_aff_list`, `union_pw_multi_aff`, `union_set`, `union_set_list`, `val`, and `val_list`.
- Standard C++ library facilities: `std::enable_if`, `std::is_base_of`, `std::is_same`, `std::string`, and `std::function`.
- The local type markers `Anonymous` and `pair<...>`, which drive many specialization choices.

## Risks

- The generated API surface is highly repetitive. A wrong return type in one specialization can silently encode an incorrect domain/range transformation while still compiling for many call sites.
- The many `= delete` declarations are part of the type-safety contract. Removing or misplacing one can make invalid isl operations available through typed wrappers.
- Pair-structured domains and ranges are easy to transpose incorrectly. The highest-risk declarations are `domain_reverse`, `range_reverse`, `curry`, `uncurry`, `wrap`, `unwrap`, `domain_factor_*`, `range_factor_*`, and `preimage_*`.
- The raw-base constructors are intentionally private. Making them public would weaken type checking by allowing arbitrary `isl::*` objects to be wrapped as any typed specialization.
- The chunk includes declarations only for most methods, so ABI/API consistency depends on matching out-of-line inline definitions elsewhere in the header.

## Unresolved Cross-Chunk References

- The chunk begins at line 8609 inside an already-open `pw_multi_aff` specialization. Its template header and initial friend declarations are in the previous chunk.
- The definitions for nearly all declared inline methods are outside this chunk. This report only covers the visible declarations and trivial forwarding bodies.
- The chunk ends at line 13088 inside `union_pw_multi_aff<Domain>`, before the rest of that specialization's API is visible.
- Types used throughout (`Anonymous`, `pair`, the typed wrapper templates, and the underlying `isl::*` wrappers) are declared outside this range.
- Friend access patterns imply private constructors are consumed by methods in later chunks that wrap raw isl operation results.
