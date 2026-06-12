# Chunk Research: chunk_072e397e5b78_0006

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 26326-32710

## Scope

This chunk is generated C++ template wrapper code for isl's typed C++ API. It starts at the closing brace of a `typed::map<pair<T1, T2>, pair<T1, T2>>::eq_at` overload whose signature begins in the previous chunk, then continues through map, map-list, multi-affine, multi-id, and multi-piecewise-affine wrappers. It ends mid-constructor for `typed::multi_pw_aff<pair<Domain2, Range2>, Range>`, so both boundaries are syntactically incomplete in isolation.

The visible implementations are thin forwarding methods: each typed method calls the corresponding `isl::map`, `isl::map_list`, `isl::multi_aff`, `isl::multi_id`, or `isl::multi_pw_aff` base-class method, stores it in `auto res`, and wraps the result in the appropriate `typed::...` specialization.

## APIs Covered

- `typed::map<pair<T1, T2>, pair<T1, T2>>` tail methods cover equality/lexicographic constraints, iteration callbacks, extraction/flattening, gist/intersection/subtraction/union, domain/range restriction, bounds, lexmin/lexmax, preimage, product/range-product, parameter projection, factorization, reversal, conversion to union map, currying/uncurrying, universe construction, and wrapping.
- `typed::map<pair<T1, T2>, pair<Range, Range2>>` is implemented from its constructors through the same map-family operations for a paired domain and independently paired range. It adds typed return rewrites such as `domain_factor_domain()` returning `typed::map<T1, pair<Range, Range2>>`, `range_factor_range()` returning `typed::map<pair<T1, T2>, Range2>`, `reverse()` returning `typed::map<pair<Range, Range2>, pair<T1, T2>>`, and `uncurry()` returning `typed::map<pair<pair<T1, T2>, Range>, Range2>`.
- `typed::map_list<Domain, Range>` provides list constructors, `add` overloads for `map` and `basic_map`, indexed access, `drop`, `foreach`, `foreach_scc`, and `set_at`.
- `typed::multi_aff<Domain>` and `typed::multi_aff<Domain, Range>` implement affine tuple construction, arithmetic, constant add/scale, conversion to maps or piecewise/union forms, element access and replacement, binding, domain/parameter gist and intersection, identity, insertion/unbinding, products, range products, pullbacks, list conversion, min/max, and union-add style operations.
- Pair-specialized `typed::multi_aff<pair<Domain2, Range2>, Range>`, `typed::multi_aff<Domain, pair<Range, Range2>>`, and `typed::multi_aff<pair<T1, T2>, pair<Range, Range2>>` repeat the same forwarding surface while preserving pair structure in return types for `domain_reverse`, `bind_domain_wrapped_domain`, factor extraction, products, range products, pullbacks, and domain subtraction.
- `typed::multi_id<Domain>` covers tuple-id construction from `space` plus `id_list` or parsed string, `at`, `list`, `set_at` by `id` or string, and `space`.
- `typed::multi_pw_aff<Domain>` and `typed::multi_pw_aff<Domain, Range>` are implemented up to the start of the next pair-domain specialization. They cover constructors from aff/multi-aff/pw-aff/space list/pw-multi-aff/string, arithmetic, constants, map/set conversion, access, binding, coalescing, domain/gist/intersection, identity, products, pullbacks, range products, scaling, element replacement, tuple renaming, subtraction, parameter unbinding, and union-add.

## Control Flow

There is almost no local control flow. Most methods execute a fixed two-step sequence:

1. Call the matching untyped base wrapper method, for example `isl::map::intersect_domain(set)` or `isl::multi_aff::pullback(ma2)`.
2. Construct and return the typed wrapper whose template parameters encode the expected domain/range shape.

The callback methods are the only visible functions with internal lambdas. `every_map`, `foreach_map`, `foreach_basic_map`, `map_list::foreach`, and `map_list::foreach_scc` adapt callbacks from untyped `isl::map`, `isl::basic_map`, or `isl::map_list` arguments back into typed wrappers before invoking user-provided `std::function` objects. The callback's boolean or void result is then forwarded to the underlying isl traversal.

## State And Data Effects

- The wrapper classes inherit from isl C++ value classes and rely on isl's copy-on-write/reference-counted object semantics; this chunk does not expose raw ownership management.
- Methods are mostly `const` and return new wrapper objects, so visible mutation is functional: operations produce transformed isl objects instead of changing C++ fields in this file.
- Constructors delegate directly to base constructors from contexts, strings, spaces, lists, and related typed wrappers.
- State encoded at the type level is the important local data effect. Domain/range template parameters are transformed through pair operations such as `product`, `range_product`, `curry`, `uncurry`, `reverse`, `domain_reverse`, `range_factor_domain`, and `range_factor_range`.
- Parameter-only contexts consistently use `typed::set<>`, `typed::basic_set<>`, `typed::point<>`, `typed::id<Anonymous>`, and `typed::id_list<Anonymous>`.

## Dependencies

- The chunk depends on class declarations and implicit constructors for `typed::map`, `typed::basic_map`, `typed::union_map`, `typed::set`, `typed::union_set`, `typed::basic_set`, `typed::point`, `typed::space`, `typed::aff`, `typed::pw_aff`, `typed::multi_aff`, `typed::multi_pw_aff`, `typed::multi_union_pw_aff`, `typed::pw_multi_aff`, `typed::union_pw_multi_aff`, `typed::multi_id`, `typed::id`, `typed::id_list`, list wrappers, `typed::fixed_box`, `typed::val`, and `typed::multi_val`.
- It depends on the untyped isl C++ wrapper methods with the same names and compatible overload sets: `isl::map`, `isl::map_list`, `isl::multi_aff`, `isl::multi_id`, and `isl::multi_pw_aff`.
- It uses `std::function`, `std::string`, `isl::ctx`, and template aliases/classes such as `pair` and `Anonymous` defined elsewhere in this header or included headers.
- Correctness depends on declarations outside this chunk matching these out-of-line template definitions exactly. Because this is a header-only template implementation, mismatched declarations would surface as compile-time errors only when the affected templates are instantiated.

## Risks And Invariants

- The key invariant is type-shape preservation. Every forwarding method must wrap the `isl::...` result in the typed wrapper whose domain/range template arguments match the mathematical operation. A wrong template argument would compile in some cases but silently weaken the typed API's domain/range guarantees.
- Boundary risk is present: the first visible line closes a method begun earlier, and the final line begins a constructor whose initializer/body are outside this chunk. This range cannot be parsed as a standalone C++ fragment.
- Many overload families differ only by wrapper type (`set`, `basic_set`, `point`, `union_set`, `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, `union_pw_multi_aff`). Generated signature drift can create ambiguous overloads or remove useful overload resolution paths.
- Callback adapters capture by reference and construct temporary typed wrappers from isl objects. User callbacks must not retain references to wrapper temporaries beyond the callback invocation unless the wrapper type itself safely owns/copies the underlying isl object.
- Several operations intentionally promote return types from precise objects to piecewise or union objects, such as intersections with `space`/`union_set`, `gist` with `union_set`, and `set_at` with `union_pw_aff`. These promotions are part of the API contract and should not be "simplified" during edits.
- `typed::map_list<Domain, Range>::set_at` visibly takes `typed::map<Domain, Anonymous>` rather than `typed::map<Domain, Range>`. That may be generated intentionally for anonymous range insertion, but it is a cross-check point against the declaration and neighboring chunks.
- String constructors and `set_range_tuple(const std::string &id)` rely on isl parsing/name lookup behavior; this chunk adds no validation beyond forwarding to isl.

## Unresolved Cross-Chunk References

- The `eq_at` overload whose closing brace appears at line 26326 starts before this chunk, so its full signature and preceding overload family must be checked in the previous chunk.
- Declarations for all implemented templates are outside this line range, earlier in `typed_cpp.h`; this chunk only shows definitions.
- The rest of `typed::multi_pw_aff<pair<Domain2, Range2>, Range>` begins at line 32697 and continues after line 32710, so its constructor bodies and subsequent methods are unresolved here.
- Definitions for later `multi_pw_aff` pair specializations, `pw_multi_aff`, `union_pw_multi_aff`, and other typed wrappers are outside this chunk.
- The actual semantics, error handling, allocation behavior, and ownership model live in the underlying isl C++ classes and C library, not in this forwarding layer.
