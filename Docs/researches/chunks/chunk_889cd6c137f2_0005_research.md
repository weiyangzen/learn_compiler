# Chunk Research: chunk_889cd6c137f2_0005

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 19448-26325

## Scope

This chunk is generated typed C++ wrapper code for isl's C++ bindings. It starts in the middle of `typed::basic_map<Domain, pair<Range, Range2>>::preimage_domain` and ends in the middle of `typed::map<pair<T1, T2>, pair<T1, T2>>::eq_at`. The visible code is almost entirely inline template method definitions that delegate to the corresponding untyped `isl::basic_map`, `isl::basic_set`, `isl::fixed_box`, `isl::id`, `isl::id_list`, and `isl::map` base-class APIs, then rewrap returned objects in `isl::typed::*` templates.

## APIs Covered

- Lines 19448-19700 finish the `typed::basic_map<Domain, pair<Range, Range2>>` specialization. Visible APIs include preimage, product, projection, range extraction/factoring, range-product/reverse, tuple renaming, space access, subtraction, union conversion, uncurry, unite, upper bound, and wrap.
- Lines 19701-20486 define `typed::basic_map<pair<T1, T2>, pair<T1, T2>>`. This self-paired map specialization exposes constructors from context/string and wrappers for apply, conversions to maps and affine forms, domain/range binding, curry/uncurry, deltas, equality detection, domain/range factorization, domain/range maps, callback iteration, gist, intersections, lexicographic extrema, preimages, products, projection, range operations, subtraction, unite, bounds, and wrapping.
- Lines 20487-21217 define `typed::basic_map<pair<T1, T2>, pair<Range, Range2>>`, a paired-domain/paired-range specialization. It mirrors the previous basic-map surface but returns mixed pair shapes such as `map<T1, pair<T2, pair<Range, Range2>>>` for `curry`, `basic_map<pair<Range, Range2>, pair<T1, T2>>` for `reverse`, and `map<pair<pair<T1, T2>, Range>, Range2>` for `uncurry`.
- Lines 21218-21460 define untyped-domain `typed::basic_set<>` methods: constructors, coalesce, equality detection, parameter dropping, callback iteration over sets/basic sets/points, gist, indicator functions, intersections, parameter affine construction, projection, affine-on-domain helpers, list/space access, subtraction, conversion to `set`/`union_set`, parameter unbinding, and unite.
- Lines 21461-21974 define `typed::basic_set<Domain>`, adding typed apply/preimage/product operations, identity and translation maps, insert-domain/unbind-param helpers, lattice/simple fixed-box hulls, lexicographic extrema, bounds, parameter handling, and typed `set_list`, `space`, `multi_val`, `multi_pw_aff`, and `pw_aff` returns.
- Lines 21975-22502 define `typed::basic_set<pair<Domain, Range>>`, the wrapped-pair set specialization. It adds pair-aware unwrap and wrapped-reverse APIs, and uses pair-shaped returns for identity, translation, product, insertion, fixed boxes, and bound helpers.
- Lines 22503-22555 define `typed::fixed_box<Domain>` and `typed::fixed_box<Domain, Range>` constructors plus `offset()`, `size()`, and `space()` wrappers.
- Lines 22556-22629 define `typed::id<Anonymous>` construction and `typed::id_list<Anonymous>` construction, mutation-like functional helpers (`add`, `drop`, `set_at`), indexing, and callback iteration including SCC traversal.
- Lines 22632-23423 define `typed::map<Domain, Range>`.
- Lines 23424-24264 define `typed::map<pair<Domain, Range>, Range2>`.
- Lines 24265-25262 define `typed::map<Domain, Domain>`.
- Lines 25263-26102 define `typed::map<Domain, pair<Range, Range2>>`.
- Lines 26103-26325 begin `typed::map<pair<T1, T2>, pair<T1, T2>>`, covering constructors through the visible `eq_at` overloads.

## Control Flow

- The dominant control flow pattern is a direct one-step delegation:
  `auto res = isl::<base>::method(args...); return typed::<wrapper>(res);`.
- Constructors delegate through initializer lists to the corresponding base wrapper (`isl::basic_map`, `isl::basic_set`, `isl::fixed_box`, `isl::id`, `isl::id_list`, or `isl::map`).
- Callback methods adapt typed callbacks to untyped isl callbacks. Examples include `every_map`, `foreach_basic_map`, `foreach_map`, `every_set`, `foreach_basic_set`, `foreach_point`, `foreach_set`, `id_list::foreach`, and `id_list::foreach_scc`. Each creates a lambda accepting raw `isl::*` values, wraps them as `typed::*`, then forwards to the caller-provided `std::function`.
- Static constructors such as `typed::map<...>::universe(space)` delegate to `isl::map::universe(space)` and rewrap the result.
- There is no local branching, looping, allocation policy, or algorithmic implementation beyond callback adapter lambdas. Semantic behavior comes from the delegated isl C++ API.

## State and Side Effects

- These wrappers hold no new data members in this chunk; state is inherited from the underlying `isl::*` C++ wrapper classes declared earlier in the file and in `isl/cpp.h`.
- The methods are functional in style from the wrapper perspective: they do not mutate local wrapper fields, but they may produce new isl objects with transformed spaces, constraints, maps, sets, IDs, or lists.
- Object lifetime, reference counting, null-state behavior, and error propagation are owned by the underlying isl C++ wrapper implementation. This chunk only changes static C++ types around returned isl objects.
- Callback adapters can execute user-provided code while isl iterates over maps, sets, points, ids, or SCC groups. Any side effects are supplied by the callback, not by this wrapper code itself.

## Dependencies

- Depends on declarations earlier in `typed_cpp.h` for typed template wrappers such as `pair`, `Anonymous`, `basic_map`, `map`, `basic_set`, `set`, `union_map`, `union_set`, `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, `union_pw_multi_aff`, `multi_union_pw_aff`, `fixed_box`, `id`, `id_list`, `space`, `point`, `val`, and `multi_val`.
- Depends on `isl/cpp.h` for the base classes and delegated operations: `isl::basic_map`, `isl::map`, `isl::basic_set`, `isl::set`, `isl::union_set`, `isl::fixed_box`, `isl::id`, `isl::id_list`, and related affine/list types.
- Depends on C++ templates and overload resolution to preserve domain/range type relationships across pair reshaping operations like `curry`, `uncurry`, `wrap`, `unwrap`, `reverse`, `domain_product`, `range_product`, and `product`.
- Depends on `std::function` for callback-taking wrappers and on the earlier includes for standard library support.

## Risks and Maintenance Notes

- The chunk is generated, highly repetitive, and type-heavy. The main correctness risk is not local logic but a wrong typed return shape or a mismatched argument type around pair transformations.
- Several methods intentionally widen return types from `basic_map`/`basic_set` to `map`, `set`, `union_map`, or `union_set` depending on isl semantics. Mechanical edits that force return types to match the receiver class would be incorrect.
- Pair operations are easy to misread. For example, `basic_map<pair<T1, T2>, pair<Range, Range2>>::curry()` returns `map<T1, pair<T2, pair<Range, Range2>>>`, while `uncurry()` returns `map<pair<pair<T1, T2>, Range>, Range2>`.
- Callback wrappers rely on temporary typed wrapper construction from raw `isl::*` callback arguments. Any change to wrapper ownership or move/copy semantics in `isl/cpp.h` could affect these adapters.
- Overload sets are dense: `apply_domain`, `apply_range`, `gist`, `intersect`, `preimage`, `product`, `range_product`, `subtract`, `unite`, `lower_bound`, and `upper_bound` commonly differ only by wrapper class or type parameter. Adding new overloads risks ambiguity.
- Because this is header-only template code, errors may appear only when specific typed combinations are instantiated by downstream Polly/isl users.

## Unresolved Cross-Chunk References

- The start of `typed::basic_map<Domain, pair<Range, Range2>>::preimage_domain` is before line 19448.
- The remainder of `typed::map<pair<T1, T2>, pair<T1, T2>>` after the visible `eq_at` overload continues after line 26325.
- Class declarations, deleted overloads, inheritance details, and private/public layout for all wrappers are earlier in `typed_cpp.h`.
- Implementations of the delegated isl operations are outside this generated header, primarily in isl's C/C++ binding implementation and the included `isl/cpp.h`.
- Any generator that produced `typed_cpp.h` is outside this chunk; changes should ideally be made in the generator rather than by hand-editing these repetitive wrapper bodies.
