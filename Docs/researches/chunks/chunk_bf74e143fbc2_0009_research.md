# Chunk Research: chunk_bf74e143fbc2_0009

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`  
Line range: 46355-52544

## Scope

This chunk is a generated inline C++ wrapper slice for isl's typed C++ API. It contains template method definitions under `isl::typed` for `union_map`, `union_pw_aff`, `union_pw_aff_list`, `union_pw_multi_aff`, `union_set`, and the beginning of `union_set_list`. The source range starts inside the `typed::union_map<Domain, pair<Range, Range2>>` specialization and ends mid-definition family for `typed::union_set_list<Domain>`.

There is no independent algorithmic implementation here. Nearly every method delegates directly to the untyped base wrapper, for example `isl::union_map::range_product(...)` or `isl::union_pw_multi_aff::pullback(...)`, stores the result in `auto res`, and returns a typed wrapper constructed from `res`. Constructors forward to the matching `isl::...` base constructors. The visible API surface is therefore a compile-time type-safety layer over existing isl C++ wrapper behavior.

## API Surface

### `typed::union_map` specializations, lines 46355-48222

The chunk begins with the tail of `typed::union_map<Domain, pair<Range, Range2>>`. Visible methods cover wrapped-range intersection, lexicographic min/max, list/parameter extraction, domain and range preimages, map products, parameter projection, range extraction/factorization, range reversal, reverse, space extraction, subtraction, domain/range subtraction, uncurry, union, universe, and wrap.

Two pair-domain/range variants are then defined:

- `typed::union_map<pair<T1, T2>, pair<T1, T2>>`, including constructors from `basic_map`, `map`, and string plus map composition, conversion to map and piecewise-affine forms, `bind_range`, `curry`, `deltas`, domain/range factorization, domain/range products, equality tests, callback iteration, gist/intersection variants, preimages, project-out helpers, subtraction, uncurry, union, universe, and wrap.
- `typed::union_map<pair<T1, T2>, pair<Range, Range2>>`, with the same generated shape but with distinct pair range types. It includes typed return rewrites such as `range_factor_domain()` to `typed::union_map<pair<T1, T2>, Range>`, `range_factor_range()` to `typed::union_map<pair<T1, T2>, Range2>`, and `reverse()` to `typed::union_map<pair<Range, Range2>, pair<T1, T2>>`.

The overloaded methods accept typed `union_map`, `basic_map`, `map`, `union_set`, `basic_set`, `set`, `point`, `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, and `union_pw_multi_aff` arguments depending on the operation. Pair-specific operations such as `intersect_domain_wrapped_domain`, `intersect_range_wrapped_domain`, `domain_factor_domain`, `domain_factor_range`, `range_factor_domain`, `range_factor_range`, `curry`, and `uncurry` are the main type-transforming APIs in this band.

### `typed::union_pw_aff`, lines 48228-49484

This band defines `typed::union_pw_aff<Anonymous>`, `typed::union_pw_aff<Domain, Anonymous>`, and `typed::union_pw_aff<pair<Domain, Domain2>, Anonymous>`.

The API includes constructors from typed `aff`, typed `pw_aff`, and string parsing with `isl::ctx`; arithmetic and union arithmetic (`add`, `sub`, `union_add`); conversion to `multi_union_pw_aff`, `pw_multi_aff`, and for non-anonymous domains `union_map`; element access and replacement (`at`, `set_at`); binding by `multi_id`, `id`, or string; domain extraction; coalescing and parameter cleanup; extraction from a typed `space`; `gist`, `gist_params`, `intersect_domain`, `intersect_domain_wrapped_domain`, and `intersect_params`; list conversion; negation; pullback/preimage helpers; range product; scaling and scale-down by `multi_val`, `val`, or `long`; range tuple renaming; space extraction; and domain subtraction.

The pair-domain specialization adds `preimage_domain_wrapped_domain`, where a map from a new `Domain3` into the first component of `pair<Domain, Domain2>` rewrites the result domain to `pair<Domain3, Domain2>`.

### `typed::union_pw_aff_list`, lines 49486-49635

The list wrappers are present for `Anonymous` and `Domain, Anonymous` element types. They provide constructors from context/size, an initial element, or string; `add` overloads for union piecewise affine, affine, and piecewise affine elements; `at`; `drop`; `set_at`; `foreach`; and `foreach_scc`.

The callback methods are one of the few non-trivial control-flow sites in the chunk. They build lambdas that accept untyped `isl::union_pw_aff` or `isl::union_pw_aff_list` callback arguments, rewrap them in the matching `typed::...` type, and then invoke the caller-provided `std::function`.

### `typed::union_pw_multi_aff`, lines 49638-51542

This is the largest visible family. It defines four specialization shapes:

- `typed::union_pw_multi_aff<Domain>`, where the domain side is anonymous and the template parameter represents the range.
- `typed::union_pw_multi_aff<Domain, Range>`.
- `typed::union_pw_multi_aff<pair<Domain, Domain2>, Range>`.
- `typed::union_pw_multi_aff<Domain, pair<Range, Range2>>` and `typed::union_pw_multi_aff<pair<T1, T2>, pair<Range, Range2>>`.

Common APIs include constructors from `multi_aff`, `pw_multi_aff`, `union_pw_aff`, and strings; arithmetic (`add`, `sub`, `union_add`) with union, multi, piecewise, and union piecewise operands; composition through `apply`; conversions to `multi_union_pw_aff`, `pw_multi_aff`, and where both domain/range are typed `union_map`; `coalesce`; domain extraction; `drop_unused_params`; static `empty`; `extract_pw_multi_aff`; `gist`; domain and parameter intersections; `pullback`; `pw_multi_aff_list`; `range_product`; `space`; and `subtract_domain`.

Pair-domain specializations add wrapped-domain APIs: `intersect_domain_wrapped_domain` and `preimage_domain_wrapped_domain`, preserving the second component while replacing/filtering the first component. Pair-range specializations add `range_factor_domain` and `range_factor_range`, splitting `pair<Range, Range2>` into separate typed range views.

### `typed::union_set`, lines 51544-52444

The chunk defines `typed::union_set<>`, `typed::union_set<Domain>`, and `typed::union_set<pair<Domain, Range>>`.

The anonymous specialization exposes constructors from `basic_set`, `point`, `set`, and strings; coalescing, equality detection, parameter cleanup, static `empty`, callback iteration (`every_set`, `foreach_point`, `foreach_set`), `extract_set`, `gist`, `intersect`, `project_out_all_params`, list/space extraction, subtraction, union, and universe.

The typed-domain variants add `apply` overloads for `union_map`, `basic_map`, and `map`, `as_set`, `gist_params`, `identity`, `intersect_params`, `lexmax`, `lexmin`, `params`, `preimage` by `multi_aff`, `pw_multi_aff`, or `union_pw_multi_aff`, and typed list extraction. The pair-domain set specialization also provides `unwrap()`, returning `typed::union_map<Domain, Range>`.

### `typed::union_set_list`, lines 52447-52544

The anonymous `union_set_list<>` wrapper is complete in this range: constructors, `add` overloads for `union_set`, `basic_set`, `point`, and `set`, `drop`, `foreach`, and `foreach_scc`. The callback wrappers mirror the `union_pw_aff_list` pattern by converting `isl::union_set` and `isl::union_set_list` callback arguments into typed wrappers.

The generic `typed::union_set_list<Domain>` specialization starts at line 52512. Constructors and `add` overloads for `union_set<Domain>`, `basic_set<Domain>`, and the signature for `point<Domain>` are visible, but the `point` body and later methods continue after the chunk boundary.

## Control Flow

The direct control flow is intentionally shallow:

- Constructor wrappers only delegate through initializer lists to `isl::union_map`, `isl::union_pw_aff`, `isl::union_pw_aff_list`, `isl::union_pw_multi_aff`, `isl::union_set`, or `isl::union_set_list`.
- Normal member functions evaluate one delegated `isl::...` call and immediately construct the typed return wrapper from the result.
- Static factories such as `empty(ctx)` call the corresponding untyped static factory and rewrap the result.
- Callback APIs (`every_map`, `foreach_map`, `every_set`, `foreach_point`, `foreach_set`, list `foreach`, and list `foreach_scc`) allocate local lambdas that translate untyped callback parameters to typed wrappers before calling the user-supplied `std::function`.

There are no loops in this chunk except those executed inside the delegated isl methods. There is no branching except whatever occurs inside user callbacks or the underlying `isl::...` implementation.

## State

The typed wrappers do not introduce new mutable state in this slice. They inherit or contain the underlying isl object state through the base C++ wrapper classes and preserve it by construction. The important state tracked by the type layer is template-level structure:

- Domain and range tags such as `Domain`, `Range`, `Range2`, `T1`, `T2`, `Domain2`, and `Arg2/Arg3`.
- Pair nesting used to model wrapped domains/ranges, products, currying, uncurrying, and tuple factorization.
- Anonymous tuple positions represented by the `Anonymous` marker.
- List element types for `union_pw_aff_list` and `union_set_list`.

Runtime ownership, reference counting, null/error state, dimensional validity, and context association remain delegated to the underlying isl C++ wrappers and C library handles. This chunk assumes those base classes validate dimensions and report errors according to isl semantics.

## Dependencies

Visible dependencies include:

- The untyped isl C++ wrapper classes: `isl::union_map`, `isl::union_pw_aff`, `isl::union_pw_aff_list`, `isl::union_pw_multi_aff`, `isl::union_set`, and `isl::union_set_list`.
- Typed wrapper classes declared earlier in `typed_cpp.h`: `typed::aff`, `typed::pw_aff`, `typed::multi_aff`, `typed::multi_pw_aff`, `typed::pw_multi_aff`, `typed::union_pw_aff`, `typed::union_pw_multi_aff`, `typed::multi_union_pw_aff`, `typed::basic_map`, `typed::map`, `typed::basic_set`, `typed::set`, `typed::point`, `typed::space`, `typed::id`, `typed::id_list`, `typed::multi_id`, `typed::val`, `typed::multi_val`, and the corresponding list types.
- Standard library types `std::string` and `std::function`.
- Template utility types or markers such as `pair<...>` and `Anonymous`, declared outside this chunk.
- The underlying isl C library behavior reached through the untyped C++ wrappers. This generated header does not implement arithmetic, set/map normalization, domain/range compatibility checks, or callback traversal itself.

## Risks And Edge Cases

- The chunk starts mid-specialization. Earlier `union_map<Domain, pair<Range, Range2>>` methods and declarations are outside this range, so a per-file report must merge the previous chunk before treating that specialization as complete.
- The chunk ends mid-method family at `typed::union_set_list<Domain>::add(const typed::point<Domain> &el) const`. The body and remaining generic list APIs are in the next chunk.
- Template return types encode semantic structure. A generated mismatch such as returning `pair<Range2, Range>` instead of `pair<Range, Range2>`, or dropping a pair component during `preimage_domain_wrapped_domain`, would compile in some contexts but corrupt the typed API contract.
- Callback wrappers capture user `std::function` objects by reference. Correctness depends on delegated isl traversal invoking callbacks synchronously during the wrapper call; storing the lambda beyond the call would be unsafe, though the normal isl C++ wrapper contract is synchronous.
- The wrappers pass typed objects to untyped base methods via implicit conversion or inheritance. Any change to base-class conversion constructors or ownership semantics could affect every method in this slice.
- Since most bodies are one-line forwarding wrappers, tests that only instantiate a small subset will miss many template errors. Broad compile coverage is needed to catch signature drift in rarely used overloads.
- String constructors delegate parsing to isl. This chunk does not constrain or validate input strings beyond the underlying parser.

## Unresolved Cross-Chunk References

- Lines before 46355 contain the beginning of the `typed::union_map<Domain, pair<Range, Range2>>` method set and the declarations that these out-of-class definitions satisfy.
- Lines after 52544 contain the body of `typed::union_set_list<Domain>::add(const typed::point<Domain> &el) const` and likely the remaining generic `union_set_list<Domain>` operations.
- Class declarations, base wrapper definitions, ownership helpers, and `pair`/`Anonymous` definitions are outside this chunk but required to compile these templates.
- Underlying isl algorithmic behavior is implemented in the untyped wrappers and C library sources outside this generated header.
