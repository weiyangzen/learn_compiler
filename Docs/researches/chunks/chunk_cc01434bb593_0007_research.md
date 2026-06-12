# Chunk Research: chunk_cc01434bb593_0007

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`  
Line range: 32711-39642

## Scope

This chunk is a generated C++ typed-wrapper implementation slice for isl C++ objects. It defines out-of-class template member functions in the `typed` namespace by forwarding to the corresponding untyped `isl::*` C++ wrapper methods, then wrapping the result back into the statically typed `typed::*` template expected by the signature.

The range starts inside the `typed::multi_pw_aff<pair<Domain2, Range2>, Range>` constructor block: line 32711 is in the body/initializer region for a constructor whose signature begins just before this chunk. The range ends at line 39642 with the signature of `typed::pw_multi_aff<pair<Domain2, Range2>, Range>::to_union_pw_multi_aff() const`; that method body continues after this chunk.

## APIs And Exports

The chunk contributes implementations for these typed wrappers:

- `typed::multi_pw_aff<pair<Domain2, Range2>, Range>` continuation at lines 32711-33368. Constructors and operations cover arithmetic (`add`, `sub`, `union_add`, `add_constant`, `neg`, `scale`, `scale_down`, `min`, `max`), conversions (`as_map`, `as_multi_aff`, `space`, `list`), domain/range operations (`domain`, `domain_reverse`, `bind`, `bind_domain`, `bind_domain_wrapped_domain`, `intersect_domain`, `gist`, `gist_params`, `intersect_params`), composition (`product`, `range_product`, `pullback`), and element replacement (`set_at`, `set_range_tuple`).
- `typed::multi_union_pw_aff<Domain>` at lines 33371-33639. This parameter-domain style specialization supports construction, arithmetic with `multi_union_pw_aff`, `multi_pw_aff`, and `union_pw_aff`, tuple binding, domain/gist/parameter restrictions, list access, scaling, `set_at`, range tuple retagging, and `space`.
- `typed::multi_union_pw_aff<Domain, Range>` at lines 33643-34021. This two-parameter specialization adds domain-aware `intersect_domain`, domain-preserving `gist`, pullbacks by `union_pw_multi_aff`, `multi_aff`, `pw_multi_aff`, and `union_pw_aff`, plus `range_product`.
- `typed::multi_val<Domain>` at lines 34025-34180. It wraps multi-value construction, coordinate access/list extraction, arithmetic, min/max, product, scaling, `set_at`, range tuple retagging, `space`, and `sub`.
- `typed::point<>`, `typed::point<Domain>`, and `typed::point<pair<Domain, Range>>` at lines 34186-35370. These wrappers expose point-as-set conversions, coalescing/equality detection, `foreach_*` callbacks, gist/intersection/union/subtraction, parameter projection, affine/multi-affine construction on a point domain, `lexmin`/`lexmax`, fixed-box helpers, preimage, product, bounds, `translation`, `unwrap`, and wrapped reversal.
- `typed::pw_aff<Anonymous>`, `typed::pw_aff<Domain, Anonymous>`, and `typed::pw_aff<pair<Domain2, Range2>, Anonymous>` at lines 35376-37614. These implement piecewise affine scalar wrappers for anonymous, typed-domain, and wrapped-domain forms. The API includes arithmetic against scalar/multi/union variants, conversions to maps/multi-affines/union forms, binding, rounding (`ceil`, `floor`), conditional selection, domain/parameter restriction, comparison set builders (`ge_set`, `gt_set`, `le_set`, `lt_set` where typed domains are present), extrema, modulo, products, pullbacks, range products, subtract-domain variants, and union-style addition.
- `typed::pw_aff_list<Anonymous>` and `typed::pw_aff_list<Domain, Anonymous>` at lines 37620-37752. These wrap list construction, append, indexing, dropping, iteration, strongly connected component traversal via `foreach_scc`, and `set_at`.
- `typed::pw_multi_aff<Domain>` at lines 37759-38264. This one-argument specialization wraps set-like piecewise multi-affine operations: construction, arithmetic with multi/union variants, `apply`, conversion to set or multi-union forms, parameter/domain handling, insertion of a domain, extrema, products, scaling, element replacement, unbind-params-insert-domain, and `union_add`.
- `typed::pw_multi_aff<Domain, Range>` at lines 38268-38949. This two-argument specialization adds map/union-map conversions, `bind_domain`, domain intersections/subtractions, pullbacks, `range_product`, and range-aware tuple retagging.
- `typed::pw_multi_aff<pair<Domain2, Range2>, Range>` begins at lines 38953-39642. This wrapped-domain specialization mirrors the two-argument `pw_multi_aff` API while preserving nested domain typing and adds wrapped-domain-specific operations such as `bind_domain_wrapped_domain`, `domain_reverse`, `intersect_domain_wrapped_domain`, and `preimage_domain_wrapped_domain`.

Every method body follows the same public implementation pattern:

```cpp
auto res = isl::<base_type>::<method>(...);
return typed::<typed_result>(res);
```

Constructors delegate directly to the corresponding `isl::<base_type>` constructor in the initializer list.

## Control Flow

There is no complex local algorithmic control flow in this chunk. Most functions are single straight-line forwarding bodies:

- constructors initialize the base class from another typed wrapper, `isl::ctx` plus string, `typed::space`, or an isl list wrapper;
- normal methods call exactly one `isl::*` base method;
- return values are wrapped into the statically typed result class named in the signature;
- void-style callback iterators call the base `foreach*` machinery with lambdas that rewrap callback arguments into typed objects before invoking the user-provided `std::function`.

The only visible nested control-flow pattern is callback adaptation in `point::every_set`, `point::foreach_basic_set`, `point::foreach_point`, `point::foreach_set`, and `pw_aff_list::foreach_scc`. These functions pass a lambda to the underlying isl wrapper. The lambda converts raw/less-typed callback arguments into typed wrappers such as `typed::set<Domain>`, `typed::basic_set<pair<Domain, Range>>`, or `typed::pw_aff<Domain, Anonymous>` and then calls the user callback.

Template overload resolution is the main "control" mechanism. Type parameters encode whether an operation returns a `set`, `map`, `union_set`, `union_map`, `multi_pw_aff`, `multi_union_pw_aff`, `pw_aff`, `pw_multi_aff`, `union_pw_aff`, `union_pw_multi_aff`, `multi_val`, `val`, `space`, `fixed_box`, or list wrapper.

## State Model

The typed classes in this chunk do not introduce independent storage or mutable local state. They inherit and wrap isl C++ value objects, so state is held by the underlying isl object handles managed by the base `isl::*` wrappers.

Important state dimensions encoded by the templates include:

- domain tuple type, represented by parameters such as `Domain`, `Domain2`, `Range2`, `Anonymous`, and wrapped `pair<...>` forms;
- range tuple type, represented by `Range`, `Range2`, `Arg1`, `Arg2`, or `Anonymous`;
- parameter-only spaces, represented by zero-argument forms such as `typed::set<>` and `typed::point<>`;
- element/list state for `multi_val` and `pw_aff_list`, where `at`, `set_at`, `list`, `foreach`, and `drop` expose or rebuild component sequences;
- relation/function state in affine wrappers, where operations such as `pullback`, `product`, `range_product`, `bind`, `domain`, `gist`, `intersect_domain`, and `subtract_domain` create transformed isl objects rather than mutating the current wrapper.

All methods are `const` except constructors, but isl C++ wrappers commonly use value semantics around reference-counted isl objects. The apparent immutability depends on the base wrapper contract outside this chunk.

## Dependencies

Direct dependencies visible in this chunk include:

- the generated declarations for all `typed::*` templates earlier in `typed_cpp.h`;
- base wrapper classes and methods in the `isl` namespace, including `isl::multi_pw_aff`, `isl::multi_union_pw_aff`, `isl::multi_val`, `isl::point`, `isl::pw_aff`, `isl::pw_aff_list`, and `isl::pw_multi_aff`;
- typed wrapper classes used as parameters and return values: `aff`, `basic_map`, `basic_set`, `fixed_box`, `id`, `id_list`, `map`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `point`, `pw_aff`, `pw_aff_list`, `pw_multi_aff`, `pw_multi_aff_list`, `set`, `set_list`, `space`, `union_map`, `union_pw_aff`, `union_pw_multi_aff`, `union_set`, `val`, `val_list`;
- C++ standard library types `std::function` and `std::string`;
- template aliases or type tags such as `pair` and `Anonymous`.

The correctness of each wrapper depends on matching declarations and generated return-type mapping in earlier parts of the same file. The actual affine/set semantics are delegated entirely to isl and are not implemented in this chunk.

## Risks And Fragility

- Boundary incompleteness: the chunk starts inside a constructor body for `multi_pw_aff<pair<Domain2, Range2>, Range>` and ends before the body of `pw_multi_aff<pair<Domain2, Range2>, Range>::to_union_pw_multi_aff()`.
- Generated return-type drift: each method trusts that the result of an untyped `isl::*` operation is compatible with the typed wrapper used in the return statement. A single wrong template argument can compile in some cases but expose a semantically wrong domain/range type.
- Wrapped-domain complexity: methods involving `pair<Domain2, Range2>` and nested `pair<pair<...>, ...>` products have dense template signatures. These are high-risk for generator mistakes in domain reversal, preimage, product, and pullback return types.
- Anonymous range overload ambiguity: several `pw_aff<..., Anonymous>` and single-argument `pw_multi_aff<Domain>` overloads mix scalar, multi, and union return forms. Changes to declarations could produce overload ambiguities or silently select a less specific overload.
- Callback adaptation lifetime/exception behavior is inherited from the isl wrapper and `std::function`. This chunk does not show whether callbacks may throw, whether isl propagates callback failures, or how temporary typed wrapper lifetimes interact with callback storage.
- Semantic preconditions are not enforced locally. Position indexes, tuple dimensions, compatible spaces, division by zero in `scale_down`/`mod`, and matching domain/range spaces are delegated to the underlying isl methods.
- This header-only/template implementation can produce broad compile failures from a local signature mismatch because many wrappers are instantiated only when used by downstream code.

## Unresolved Cross-Chunk References

- Previous chunk: the signature and start of the constructor whose initializer/body reaches line 32711 are outside this range.
- Previous chunk: class declarations, constructors for earlier overloads, include guards, namespace openings, type aliases such as `pair`/`Anonymous`, and base typed wrapper definitions are outside this range.
- Previous chunk: the beginning of the generated `multi_pw_aff<Domain, Range>` non-wrapped specialization precedes this chunk and is needed to compare generator symmetry.
- Next chunk: `typed::pw_multi_aff<pair<Domain2, Range2>, Range>::to_union_pw_multi_aff() const` starts at line 39642 but its body and following `union_add` overloads continue after this range.
- Next chunk: later specializations for range-wrapped `pw_multi_aff<Domain, pair<Range, Range2>>` and/or subsequent generated classes likely continue the same forwarding pattern and are needed for full file-level coverage.
- External isl context: the behavior of each forwarded operation, ownership/reference counting, error propagation, and dimensional compatibility checks are defined in isl's C/C++ implementation, not in this chunk.
