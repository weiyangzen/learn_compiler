# Chunk Research: chunk_37aa42134fa2_0004

Source: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 13089-19447

## Scope

This chunk covers the tail of typed `union_pw_multi_aff` declarations, typed `union_set`, `union_set_list`, `val`, and `val_list` declarations, then a long inline implementation block for typed wrappers around `aff`, `aff_list`, and `basic_map`. The file is a generated C++ typed facade over isl's untyped C++ wrapper classes; most methods directly forward to the base `isl::...` method and wrap the returned untyped object in the corresponding `typed::...` class.

The range starts in the middle of a `union_pw_multi_aff<Domain>` declaration and ends in the middle of the `basic_map<Domain, pair<Range, Range2>>::preimage_domain` overload group.

## APIs Declared In This Chunk

### `typed::union_pw_multi_aff`

The chunk declares several specializations:

- `union_pw_multi_aff<Domain, Range>` at lines 13125-13279.
- `union_pw_multi_aff<pair<Domain, Domain2>, Range>` at lines 13281-13440.
- `union_pw_multi_aff<Domain, pair<Range, Range2>>` at lines 13442-13597.
- `union_pw_multi_aff<pair<T1, T2>, pair<Range, Range2>>` at lines 13599-13759.

These classes derive from `isl::union_pw_multi_aff`, expose a private constructor from the base type, and provide a static `from(const isl::union_pw_multi_aff&)`. They accept implicit construction from typed `multi_aff`, `pw_multi_aff`, and `union_pw_aff` with matching typed domains/ranges, plus an explicit string parser constructor.

Important method families include:

- Arithmetic and union-like combination: `add`, `sub`, `union_add`.
- Composition and preimage-like operations: `apply`, `pullback`, `preimage_domain_wrapped_domain`.
- Conversion: `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`.
- Domain/range shaping: `domain`, `intersect_domain`, `intersect_domain_wrapped_domain`, `intersect_params`, `subtract_domain`, `range_product`, `range_factor_domain`, `range_factor_range`.
- Extraction and metadata: `extract_pw_multi_aff`, `pw_multi_aff_list`, `space`, `empty`, `coalesce`, `drop_unused_params`, `gist`.

The specializations use deleted overloads to prevent invalid type relationships. For example, non-wrapped-domain variants delete `intersect_domain_wrapped_domain` and `preimage_domain_wrapped_domain`, while pair-domain variants expose wrapped-domain methods over the first pair component. Pair-range variants expose `range_factor_domain` and `range_factor_range`; non-pair ranges delete those factor methods.

### `typed::union_set`

The chunk declares:

- Untyped `union_set<>` at lines 13761-13886.
- Typed `union_set<Domain>` at lines 13888-14024.
- Wrapped-domain `union_set<pair<Domain, Range>>` at lines 14026-14163.

The typed variants derive from `isl::union_set`, use private base constructors and `from`, and allow implicit construction from matching `basic_set`, `point`, and `set`.

Major method groups:

- Application: typed `apply` maps a union set through `union_map`, `basic_map`, or `map`, with return range type inferred from the map.
- Set conversions and extraction: `as_set`, `extract_set`, `set_list`, `space`, `params`.
- Traversal and predicates: `every_set`, `foreach_point`, `foreach_set`.
- Simplification: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_params`, `project_out_all_params`.
- Set algebra: `intersect`, `intersect_params`, `subtract`, `unite`, `universe`, `lexmin`, `lexmax`.
- Shape transforms: `identity`, `preimage`, and for pair domains `unwrap` returning `union_map<Domain, Range>`.

The untyped `union_set<>` intentionally deletes many operations that require domain typing, such as `apply`, `as_set`, `identity`, `lexmin`, `lexmax`, `params`, and typed `preimage`.

### `typed::union_set_list`

The chunk declares:

- `union_set_list<>` at lines 14165-14251.
- `union_set_list<Domain>` at lines 14253-14344.

Both wrap `isl::union_set_list`, with constructors from context/capacity, one element, or string. They expose `add`, `drop`, `foreach`, and `foreach_scc`. The typed version also exposes `at(int)` and a suspiciously narrow `set_at(int, const typed::union_set<Anonymous>&)` signature, while `get_at` is deleted. The untyped version deletes `at`, `get_at`, and `set_at`.

### `typed::val<Anonymous>` and `typed::val_list<Anonymous>`

`val<Anonymous>` at lines 14346-14431 wraps scalar isl values and exposes arithmetic-like operations: construction from long/string, `add`, `ceil`, `floor`, `max`, `min`, `mod`, `neg`, and `sub`. Direct `get_num_si` and `get_den_si` are deleted in this typed facade.

`val_list<Anonymous>` at lines 14433-14513 wraps `isl::val_list`, with constructors, `add`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`. It also supports long overloads for `add` and `set_at`.

## APIs Implemented In This Chunk

### `typed::aff` Implementations

Lines 14515-16793 implement `typed::aff` methods for these variants:

- `aff<Anonymous>`.
- `aff<Domain, Anonymous>`.
- `aff<pair<Domain2, Range2>, Anonymous>`.

Each method follows a consistent pattern:

```cpp
auto res = isl::aff::<method>(...);
return typed::<ReturnType>(res);
```

The implemented API surface covers:

- Arithmetic and scalar operations: `add`, `sub`, `add_constant`, `scale`, `scale_down`, `mod`, `neg`, `ceil`, `floor`, `min`, `max`, `union_add`.
- Conversion to related wrappers: `as_aff`, `as_map`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`, `to_multi_pw_aff`, `to_multi_union_pw_aff`, `to_pw_multi_aff`, `to_union_pw_aff`, `to_union_pw_multi_aff`.
- Domain and parameter handling: `domain`, `params`, `gist`, `gist_params`, `intersect_domain`, `intersect_params`, `subtract_domain`, `insert_domain`, `unbind_params_insert_domain`, `bind`, `bind_domain`, `bind_domain_wrapped_domain`.
- Comparisons producing typed sets for domainful variants: `ge_set`, `gt_set`, `le_set`, `lt_set`.
- Composition and shape operations: `apply`, `pullback`, `product`, `range_product`, `set_at`, `set_range_tuple`, `identity`, `domain_reverse`, `preimage_domain_wrapped_domain`.
- List and extraction helpers: `list`, `pw_multi_aff_list`, `extract_pw_multi_aff`, `constant_val`, `constant_multi_val`.

The pair-domain variant adds operations that only make sense for wrapped domains, such as `bind_domain_wrapped_domain`, `domain_reverse`, `intersect_domain_wrapped_domain`, and `preimage_domain_wrapped_domain`.

### `typed::aff_list` Implementations

Lines 16795-16918 implement `aff_list<Anonymous>` and `aff_list<Domain, Anonymous>`. They wrap constructors, `add`, `at`, `drop`, `set_at`, and callback methods `foreach` and `foreach_scc`.

The callback methods allocate local lambdas that receive untyped `isl::aff` or `isl::aff_list` values, wrap them in typed objects, and call the supplied `std::function`. The lambdas capture by reference.

### `typed::basic_map` Implementations

Lines 16920-19447 implement direct wrappers for several `basic_map` variants:

- `basic_map<Domain, Range>` from lines 16920-17583.
- `basic_map<pair<Domain, Range>, Range2>` from lines 17585-18281.
- `basic_map<Domain, Domain>` from lines 18283-19001.
- Start of `basic_map<Domain, pair<Range, Range2>>` from lines 19003-19447.

Major method groups include:

- Composition: `apply_domain`, `apply_range`.
- Conversion: `as_map`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_pw_multi_aff`, `to_union_map`.
- Domain/range access and binding: `domain`, `range`, `bind_domain`, `bind_range`, `domain_map`, `range_map`, `domain_map_union_pw_multi_aff`, `space`, `wrap`.
- Products and tuple reshaping: `domain_product`, `range_product`, `product`, `reverse`, `domain_reverse`, `curry`, `flatten_domain`, `flatten_range`, `set_domain_tuple`, `set_range_tuple`.
- Simplification and gist: `coalesce`, `detect_equalities`, `drop_unused_params`, `gist`, `gist_domain`, `gist_params`, `project_out_all_params`, `project_out_param`.
- Intersection and subtraction: `intersect`, `intersect_domain`, `intersect_domain_wrapped_domain`, `intersect_range`, `intersect_range_wrapped_domain`, `intersect_params`, `subtract`, `subtract_domain`, `subtract_range`.
- Bounds and lexicographic extrema: `lexmax`, `lexmin`, `lexmax_pw_multi_aff`, `lexmin_pw_multi_aff`, `lower_bound`, `upper_bound`, `max_multi_pw_aff`, `min_multi_pw_aff`, plus same-domain-only `eq_at`, `lex_ge_at`, `lex_gt_at`, `lex_le_at`, and `lex_lt_at`.
- Preimages: `preimage_domain` and `preimage_range` for `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, and `union_pw_multi_aff` where declared in the surrounding class definitions.
- Iteration: `every_map`, `foreach_basic_map`, `foreach_map`, and list extraction through `map_list`.

As with `aff_list`, callback methods create lambdas that wrap base `isl` values into typed objects before invoking user callbacks.

## Control Flow

There is almost no local branching in this chunk. Control flow is either:

- Constructor delegation to the base isl wrapper.
- A single `isl::<class>::<method>` call followed by typed wrapping of `res`.
- Callback adapter flow for `foreach`, `foreach_scc`, `every_set`, `foreach_set`, `foreach_map`, and related list iteration methods.

The compile-time control flow is more important than runtime control flow. Template parameters encode domain/range relationships, while overload resolution and `= delete` decide which isl operations are legal for a typed wrapper. Specializations for pair domains and pair ranges model isl's wrapped tuple semantics at compile time.

## State And Ownership

Each typed wrapper inherits the corresponding `isl::` wrapper and stores no additional fields in this chunk. State is the underlying isl handle owned by the base C++ object. Private constructors from base `isl::...` types are used internally by friends and static `from` helpers to rewrap returned values.

The wrappers rely on isl C++ value semantics and reference-counted isl objects. Methods are `const` but return new wrapper objects, matching isl's functional style. Callback methods pass temporary typed wrappers into user `std::function` callbacks.

## Dependencies

This chunk depends on:

- Existing class declarations for `typed::aff`, `basic_map`, `union_pw_multi_aff`, `union_set`, `val`, `space`, `id`, `multi_id`, `basic_set`, `set`, `point`, `map`, `union_map`, `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, `union_pw_aff`, `multi_union_pw_aff`, `multi_val`, list wrappers, and `fixed_box`.
- Type tags `Anonymous` and `pair<...>`.
- Standard library facilities: `std::enable_if`, `std::is_base_of`, `std::is_same`, `std::function`, and `std::string`.
- The underlying isl C++ API methods named by each wrapper call, such as `isl::aff::add`, `isl::basic_map::intersect_range`, `isl::union_set::unite`, and similar.

## Risks

- This is generated, repetitive template code. A single mistyped return type can compile only for some instantiations, so errors may be discovered late when a specific overload is used.
- The chunk uses private base constructors plus broad friendship across typed wrapper templates. This is necessary for generated wrapping, but it makes encapsulation dependent on consistent generator output.
- Deleted overloads are part of the API contract. Removing or changing one can silently allow semantically invalid untyped isl operations through the typed facade.
- Pair-domain and pair-range wrappers are especially error-prone because their return types encode nested `pair<...>` transformations. Examples include wrapped-domain preimages, `domain_reverse`, `range_product`, and `wrap`.
- Callback adapters capture the user `std::function` by reference. This is safe for synchronous isl traversal, but would be unsafe if an underlying isl API ever stored callbacks beyond the call.
- Some wrapper signatures deserve cross-checking against declarations outside this chunk. In particular, `union_set_list<Domain>::set_at(int, const typed::union_set<Anonymous>&)` appears surprising for a typed list and may be generator-intentional or a mismatch.

## Unresolved Cross-Chunk References

- Lines 13089-13123 are the end of a `union_pw_multi_aff<Domain>` declaration that starts before this chunk. Its class header, constructors, and earlier methods are outside this range.
- Most declarations in lines 13125-14513 are implemented later in `typed_cpp.h`, outside this chunk. This report only observes the declarations here, except for the `aff`, `aff_list`, and `basic_map` implementations included in this range.
- `typed::aff` class declarations are before this chunk; this chunk implements many of their methods but does not show their full declared API or deleted overloads.
- `typed::basic_map` declarations are before this chunk; this chunk implements several specializations but does not show the full overload set.
- The range ends at line 19447 before the body of `basic_map<Domain, pair<Range, Range2>>::preimage_domain(const typed::pw_multi_aff<Domain2, Domain>&)` appears. The method body and remaining overloads continue in the next chunk.
- The correctness of forwarding calls depends on upstream isl wrapper semantics and generated declarations outside this chunk.
