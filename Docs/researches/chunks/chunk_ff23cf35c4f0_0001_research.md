# Chunk Research: chunk_ff23cf35c4f0_0001

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`  
Line range: 1-4368

## Scope

This chunk is the opening portion of an automatically generated C++ typed binding layer for isl. It starts the `isl::typed` namespace, introduces compile-time domain/range marker machinery, forward-declares all typed wrapper templates, and declares wrapper specializations through the first part of `map<pair<T1, T2>, pair<T1, T2>>`.

The chunk is declaration-heavy. Method bodies are not present here; most APIs are declared `inline` and are expected to be defined later in the same header after the class declarations.

## APIs Declared

### Common Type Machinery

- `template <typename Domain, typename Range> struct pair {};` models wrapped tuple/domain-range product types at the C++ type level.
- `struct Anonymous;` is the sentinel used for untyped or unnamed dimensions.
- Forward declarations cover the generated typed wrappers:
  `aff`, `aff_list`, `basic_map`, `basic_set`, `fixed_box`, `id`, `id_list`, `map`, `map_list`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `point`, `pw_aff`, `pw_aff_list`, `pw_multi_aff`, `pw_multi_aff_list`, `set`, `set_list`, `space`, `union_map`, `union_pw_aff`, `union_pw_aff_list`, `union_pw_multi_aff`, `union_set`, `union_set_list`, `val`, and `val_list`.
- Alias templates add an `Anonymous` range/domain endpoint:
  `aff_on`, `aff_list_on`, `pw_aff_on`, `pw_aff_list_on`, `union_pw_aff_on`, and `union_pw_aff_list_on`.

### Wrapper Construction Pattern

Every wrapper in this chunk publicly derives from the corresponding untyped `isl::*` C++ wrapper, for example:

- `typed::aff<...> : public isl::aff`
- `typed::basic_map<...> : public isl::basic_map`
- `typed::basic_set<...> : public isl::basic_set`
- `typed::map<...> : public isl::map`

The repeated construction pattern is:

- Default constructor.
- Conversion/copy constructors constrained by `std::enable_if` and `std::is_base_of`, allowing typed wrappers with derived marker types to convert to less-derived marker types.
- A private constructor from the underlying `isl::*` base type, enabled only for the exact base class.
- Public `static from(const isl::* &obj)` factory, which uses the private base constructor.
- Constructors from `isl::ctx` plus textual representation for most value classes/lists.
- Large friend lists giving all typed wrappers access to private base constructors.

### `aff` and `aff_list`

The chunk declares:

- `aff<Anonymous>`
- `aff<Domain, Anonymous>`
- `aff<pair<Domain2, Range2>, Anonymous>`
- `aff_list<Anonymous>`
- `aff_list<Domain, Anonymous>`

`aff` exposes arithmetic and conversion APIs around affine expressions:

- Arithmetic: `add`, `sub`, `neg`, `scale`, `scale_down`, `mod`, `add_constant`, `ceil`, `floor`, `min`, `max`, `union_add`.
- Conversions: `as_aff`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_set`, `as_map`, `as_union_map`, `to_multi_pw_aff`, `to_multi_union_pw_aff`, `to_pw_multi_aff`, `to_union_pw_aff`, `to_union_pw_multi_aff`.
- Domain and parameter operations: `domain`, `params`, `gist`, `gist_params`, `drop_unused_params`, `intersect_domain`, `intersect_params`, `subtract_domain`, `insert_domain`, `bind`, `bind_domain`, `unbind_params_insert_domain`.
- Relational set builders where type-compatible: `ge_set`, `gt_set`, `le_set`, `lt_set`.
- Composition/product APIs: `apply`, `pullback`, `product`, `range_product`, `set_range_tuple`, `set_at`.
- Wrapped-domain special cases for `pair<...>` domains: `domain_reverse`, `bind_domain_wrapped_domain`, `intersect_domain_wrapped_domain`, `preimage_domain_wrapped_domain`.

`aff_list` exposes list construction and mutation APIs:

- `add`, `at`, `drop`, `set_at`
- iteration callbacks: `foreach`, `foreach_scc`
- generated `get_at` aliases are explicitly deleted.

### `basic_map`

The chunk declares these `basic_map` specializations:

- `basic_map<Domain, Range>`
- `basic_map<pair<Domain, Range>, Range2>`
- `basic_map<Domain, Domain>`
- `basic_map<Domain, pair<Range, Range2>>`
- `basic_map<pair<T1, T2>, pair<T1, T2>>`
- `basic_map<pair<T1, T2>, pair<Range, Range2>>`

The core API surface covers:

- Composition: `apply_domain`, `apply_range`.
- Conversion: `as_map`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_pw_multi_aff`, `to_union_map`, `wrap`, `reverse`.
- Domain/range extraction and binding: `domain`, `range`, `bind_domain`, `bind_range`, `domain_map`, `range_map`, `domain_map_union_pw_multi_aff`.
- Simplification: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_domain`, `gist_params`, `project_out_*`.
- Intersection/subtraction/union: `intersect`, `intersect_domain`, `intersect_range`, `intersect_params`, `subtract`, `subtract_domain`, `subtract_range`, `unite`.
- Lexicographic and bounds helpers: `lexmax`, `lexmin`, `lexmax_pw_multi_aff`, `lexmin_pw_multi_aff`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`.
- Product and preimage helpers: `domain_product`, `range_product`, `product`, `preimage_domain`, `preimage_range`.
- Traversal: `foreach_basic_map`, `foreach_map`, `every_map`, `map_list`.
- Shape-specific tuple operations: `curry`, `uncurry`, `flatten_domain`, `flatten_range`, `domain_factor_domain`, `domain_factor_range`, `range_factor_domain`, `range_factor_range`, `domain_reverse`, `range_reverse`, `intersect_*_wrapped_domain`.

Specializations with paired domain/range types selectively enable wrapped tuple operations. For example, `basic_map<pair<Domain, Range>, Range2>` enables `curry`, `domain_factor_domain`, `domain_factor_range`, `domain_reverse`, and `intersect_domain_wrapped_domain`, while a plain `basic_map<Domain, Range>` deletes those operations.

### `basic_set`

The chunk declares:

- `basic_set<>`
- `basic_set<Domain>`
- `basic_set<pair<Domain, Range>>`

Key APIs include:

- Construction from `point` and string.
- Conversion/application: `apply`, `as_set`, `as_pw_multi_aff`, `to_set`, `to_union_set`.
- Set operations: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_params`, `intersect`, `intersect_params`, `subtract`, `unite`.
- Domain-valued helpers: `identity`, `indicator_function`, `insert_domain`, `translation`, `unwrap`, `wrapped_reverse`.
- Bounds and extrema: `lexmax`, `lexmin`, `lexmax_pw_multi_aff`, `lexmin_pw_multi_aff`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`, `plain_multi_val_if_fixed`.
- Parameter and projection helpers: `params`, `project_out_all_params`, `project_out_param`, `param_pw_aff_on_domain`, `pw_aff_on_domain`, `pw_multi_aff_on_domain`, `unbind_params`, `unbind_params_insert_domain`.
- Iteration: `foreach_basic_set`, `foreach_set`, `foreach_point`, `every_set`, `set_list`.

`basic_set<>` represents parameter-only or anonymous shape and deletes most dimension-sensitive APIs. `basic_set<Domain>` enables ordinary domain set behavior. `basic_set<pair<Domain, Range>>` additionally enables `unwrap()` to `typed::map<Domain, Range>` and `wrapped_reverse()`.

### `fixed_box`

The chunk declares:

- `fixed_box<Domain>`
- `fixed_box<Domain, Range>`

The API is small:

- `offset()`
- `size()`
- `space()`

Generated `get_offset`, `get_size`, and `get_space` aliases are deleted. For `fixed_box<Domain, Range>`, `offset()` is typed as `multi_aff<Domain, Range>`, while `size()` returns `multi_val<Range>`.

### `id` and `id_list`

The chunk declares:

- `id<Anonymous>`
- `id_list<Anonymous>`

`id<Anonymous>` is constructible from `isl::id` or from context/string, with `get_name()` deleted in the typed layer.

`id_list<Anonymous>` exposes:

- constructors from context/count, single id, or string;
- `add` overloads for typed id and string;
- `at`, `drop`, `set_at`;
- `foreach` and `foreach_scc`;
- generated `get_at` deleted.

### `map`

The chunk declares complete or partial declarations for:

- `map<Domain, Range>`
- `map<pair<Domain, Range>, Range2>`
- `map<Domain, Domain>`
- `map<Domain, pair<Range, Range2>>`
- beginning of `map<pair<T1, T2>, pair<T1, T2>>` through line 4368

The `map` APIs mirror `basic_map` but include additional overloads that accept `basic_map` as input and include static universe creation:

- Composition: `apply_domain`, `apply_range`.
- Conversion: `as_map`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_pw_multi_aff`, `to_union_map`, `wrap`, `reverse`, `universe`.
- Domain/range operations: `domain`, `range`, `bind_domain`, `bind_range`, `set_domain_tuple`, `set_range_tuple`, `space`.
- Simplification and restrictions: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_domain`, `gist_params`, `intersect`, `intersect_domain`, `intersect_range`, `intersect_params`, `subtract`, `subtract_domain`, `subtract_range`, `unite`.
- Products/preimages: `domain_product`, `range_product`, `product`, `preimage_domain`, `preimage_range`.
- Lexicographic/bound operations: `eq_at`, `lex_ge_at`, `lex_gt_at`, `lex_le_at`, `lex_lt_at`, `lexmax`, `lexmin`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`.
- Traversal: `foreach_basic_map`, `foreach_map`, `every_map`, `map_list`.
- Pair-shape operations: `curry`, `uncurry`, `flatten_domain`, `flatten_range`, `domain_factor_*`, `range_factor_*`, `domain_reverse`, `range_reverse`, and wrapped-domain intersection variants.

`map<Domain, Range>` deletes pair-only APIs such as `curry`, `uncurry`, `flatten_domain`, `flatten_range`, wrapped-domain intersection, and factor/reverse operations. `map<pair<Domain, Range>, Range2>` enables domain-pair operations and deletes range-pair-only operations. `map<Domain, pair<Range, Range2>>` does the reverse. `map<Domain, Domain>` enables `eq_at` and lexicographic comparisons against compatible affine/multi-affine expressions because the domain and range marker types match.

The line range ends inside `map<pair<T1, T2>, pair<T1, T2>>`, after declarations for `preimage_range(...)`. The remainder of this specialization is outside the chunk.

## Control Flow

There is no runtime control flow in this chunk. The control behavior is almost entirely compile-time:

- Template partial specializations choose API signatures based on whether a domain/range is plain, anonymous, equal to the other side, or represented as `pair<...>`.
- SFINAE constructors allow implicit typed upcasts when marker types satisfy `std::is_base_of`.
- Inapplicable methods are intentionally declared as `= delete`, making invalid shape operations fail at compile time.
- Callback APIs (`foreach`, `foreach_scc`, `every_map`, `foreach_set`, `foreach_point`, etc.) declare future runtime traversal behavior but provide no implementation here.

Runtime behavior, ownership behavior, exception/null semantics, and actual calls into isl are unresolved in this chunk because method bodies are later in the file.

## State and Ownership

The typed wrappers do not introduce new data members in this chunk. Their state is inherited from the underlying `isl::*` C++ wrapper classes.

Important state/ownership implications visible here:

- The private constructors from `isl::*` bases imply typed wrappers are thin views/wrappers around existing isl C++ wrapper objects.
- `from(const isl::* &obj)` is the main escape hatch from untyped isl objects back into the typed layer.
- The generated friend lists allow all typed wrappers to construct each other from underlying isl objects, bypassing public base constructors while keeping external users on typed APIs.
- There is no explicit validation in the declarations that an `isl::*` object's runtime space actually matches the compile-time marker type. That must be handled by generation discipline, later method bodies, or the underlying isl operations.

## Dependencies

Direct includes:

- `<type_traits>` for `std::enable_if`, `std::is_base_of`, and `std::is_same`.
- `<isl/cpp.h>` for all underlying `isl::*` wrapper classes and supporting types such as `isl::ctx`.

Transitive or implied dependencies:

- `std::string` and `std::function` are used in declarations and are likely provided by `isl/cpp.h` or its includes.
- All method bodies depend on later inline definitions in this generated header.
- The API shape depends on isl concepts: sets, maps, affine expressions, piecewise affine expressions, multi-affine expressions, union maps/sets, tuple spaces, parameters, wrapped domains/ranges, lexicographic extrema, and polyhedral products/preimages.

## Risks and Sharp Edges

- This is generated code with extensive repetition. A generator bug in one specialization can silently create type-inconsistent APIs across many wrappers.
- The typed layer enforces static shapes but still wraps untyped `isl::*` state. `from(const isl::*&)` can attach an arbitrary compile-time type to an arbitrary runtime isl object unless later code validates it.
- Many methods are `= delete` to prevent invalid shape operations. Consumer code may need non-obvious type transformations, such as wrapping, unwrapping, flattening, or using `pair<...>`, before an operation becomes available.
- `Anonymous` is used both as a sentinel and as a real type parameter in generated signatures. Misreading `Anonymous` as an ordinary user marker can obscure whether a method is parameter-only, untyped, or flattened.
- Equality-specialized wrappers such as `map<Domain, Domain>` and `basic_map<Domain, Domain>` expose more `eq_at` and lexicographic APIs than generic `Domain, Range` wrappers. Overload resolution may change substantially when a type parameter becomes equal to another.
- The line range cuts through a class declaration, so any per-file analysis needs to merge with the next chunk before reasoning about the full `map<pair<T1, T2>, pair<T1, T2>>` API.

## Unresolved Cross-Chunk References

- Inline method definitions for every declaration in this chunk appear later in `typed_cpp.h`; actual calls into `isl::*` are not visible here.
- The remainder of `map<pair<T1, T2>, pair<T1, T2>>` continues after line 4368, including later product/projection/range/space/subtract/unite/universe/bounds/wrap declarations and the closing brace.
- Later wrapper declarations not included in this chunk include `map<pair<T1,T2>, pair<Range,Range2>>`, `map_list`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `point`, `pw_aff`, `pw_aff_list`, `pw_multi_aff`, `pw_multi_aff_list`, `set`, `set_list`, `space`, `union_map`, `union_pw_aff`, `union_pw_aff_list`, `union_pw_multi_aff`, `union_set`, `union_set_list`, `val`, and `val_list`.
- The source generator for this file is not visible in this chunk, so the origin of deleted overload choices and specialization coverage cannot be confirmed here.
