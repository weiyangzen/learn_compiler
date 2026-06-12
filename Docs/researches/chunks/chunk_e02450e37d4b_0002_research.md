# Chunk Research: chunk_e02450e37d4b_0002

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/typed_cpp.h`
Line range: 4369-8608

## Scope

This chunk is a declaration-heavy segment of isl's generated typed C++ wrapper header. It lives inside `namespace isl::typed` and declares template specializations that wrap untyped `isl::map`, `isl::map_list`, `isl::multi_aff`, `isl::multi_id`, `isl::multi_pw_aff`, `isl::multi_union_pw_aff`, `isl::multi_val`, `isl::point`, `isl::pw_aff`, `isl::pw_aff_list`, and `isl::pw_multi_aff`.

The range starts in the middle of `map<pair<T1, T2>, pair<T1, T2>>`, then fully declares `map<pair<T1, T2>, pair<Range, Range2>>`, `map_list<Domain, Range>`, several `multi_aff` and `multi_pw_aff` specializations, `multi_id`, `multi_union_pw_aff`, `multi_val`, the three visible `point` specializations, three `pw_aff` specializations, two `pw_aff_list` specializations, and most of `pw_multi_aff<Domain>` / `pw_multi_aff<Domain, Range>`. It ends immediately after opening `pw_multi_aff<pair<Domain2, Range2>, Range>`, so that specialization is continued in the next chunk.

## APIs And Exported Surface

- Every wrapper struct publicly derives from the corresponding untyped isl C++ value type, such as `isl::map`, `isl::multi_aff`, `isl::point`, or `isl::pw_aff`.
- Each struct repeats a broad `friend struct` list for every typed wrapper family. This allows typed wrappers to use each other's private base-object constructors while preventing arbitrary external construction from raw isl objects.
- Most wrappers expose a default constructor, a covariant typed copy constructor guarded by `std::enable_if` and `std::is_base_of`, a private raw-base constructor, and a public `static from(const isl::<type> &obj)` factory.
- String/context constructors are declared for most concrete isl value families, for example `map(ctx, str)`, `multi_aff(ctx, str)`, `multi_pw_aff(ctx, str)`, `multi_union_pw_aff(ctx, str)`, `multi_val(ctx, str)`, and `pw_aff(ctx, str)`.
- Common typed algebra APIs include `add`, `sub`, `union_add`, `neg`, `scale`, `scale_down`, `min`, `max`, `min_multi_val`, `max_multi_val`, `product`, `range_product`, `pullback`, and `preimage` or `preimage_domain_wrapped_domain`.
- Common conversion APIs include `as_map`, `as_set`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`, `to_multi_pw_aff`, `to_multi_union_pw_aff`, `to_pw_multi_aff`, `to_union_pw_multi_aff`, `to_set`, and `to_union_set`.
- Common domain/range/context APIs include `domain`, `range`, `params`, `gist`, `gist_domain`, `gist_params`, `intersect`, `intersect_domain`, `intersect_params`, `subtract_domain`, `drop_unused_params`, `coalesce`, `identity`, `space`, `list`, `at`, and `set_at`.
- Map-specific APIs in this chunk include typed `apply_domain`, `apply_range`, `bind_domain`, `bind_range`, `curry`, `uncurry`, `domain_factor_domain`, `domain_factor_range`, `range_factor_domain`, `range_factor_range`, `domain_map`, `range_map`, `domain_product`, `range_product`, `domain_reverse`, `range_reverse`, `lexmin`, `lexmax`, bounds, `wrap`, `unite`, and `subtract`.
- List APIs are small and container-like: `map_list` supports construction, `add`, `at`, `drop`, `foreach`, `foreach_scc`, and `set_at`; `pw_aff_list` similarly supports construction, `add`, `at`, `drop`, `foreach`, and `set_at`.
- Point APIs expose point-as-set behavior: `apply`, `as_set`, `coalesce`, `detect_equalities`, `foreach_*`, `gist`, `intersect`, `product`, parameter projection, conversion to set/union set, `translation`, bounds, `multi_val`, and `plain_multi_val_if_fixed` where meaningful.
- `= delete` declarations are part of the public API contract. They intentionally remove untyped, ambiguous, or shape-invalid operations while leaving the generated name visible for diagnostics.

## Control Flow

There is no executable control flow in this chunk. It contains declarations only: constructors, factories, member functions, templates, deleted overloads, and private/public access sections.

The effective "control" is compile-time overload resolution:

- Template parameter shapes encode domain and range structure. Examples include plain domain wrappers, two-argument domain/range wrappers, wrapped-domain forms such as `pair<Domain2, Range2>`, wrapped-range forms such as `pair<Range, Range2>`, and fully wrapped map forms such as `pair<T1, T2> -> pair<Range, Range2>`.
- SFINAE copy constructors allow conversion from wrappers with derived tag types to wrappers with base tag types, but not the reverse.
- Private raw-base constructors force raw `isl::*` objects to enter the typed layer only through `from` or through friend wrappers.
- Deleted methods steer callers away from invalid shape combinations, for example anonymous-domain operations that require a typed domain, `get_*` aliases that are intentionally unavailable, and tuple-changing calls that would lose the encoded C++ type.

The actual runtime behavior of declared methods is unresolved here because inline definitions appear later in the file, outside this chunk.

## State And Data Effects

- The structs add no data members in this chunk; state is inherited from the underlying value-semantic isl C++ wrapper object.
- Methods are declared `const` and return new typed wrapper values. This follows isl's functional style where operations produce transformed objects rather than mutating the visible wrapper in place.
- Typestate is carried entirely by C++ template parameters such as `Domain`, `Range`, `pair<Domain, Range>`, and `Anonymous`. These parameters describe tuple shape and are not runtime storage.
- The private raw-base constructors are a key state boundary: they preserve the invariant that a typed wrapper's C++ type matches the isl space shape promised by the generator.
- Callback APIs such as `foreach_map`, `foreach_basic_map`, `foreach_set`, `foreach_point`, `foreach`, and `foreach_scc` accept `std::function` callbacks over typed wrappers. Their runtime traversal behavior depends on definitions outside the chunk.

## Dependencies

- This chunk depends on earlier declarations in the same header for `typed::pair`, `Anonymous`, and all wrapper forward declarations.
- It depends on `<type_traits>` for `std::enable_if`, `std::is_base_of`, and `std::is_same`.
- It depends on `<isl/cpp.h>` for the untyped base classes and related types: `isl::map`, `isl::map_list`, `isl::multi_aff`, `isl::multi_id`, `isl::multi_pw_aff`, `isl::multi_union_pw_aff`, `isl::multi_val`, `isl::point`, `isl::pw_aff`, `isl::pw_aff_list`, `isl::pw_multi_aff`, `isl::ctx`, and other isl value wrappers.
- It depends on `std::string` and `std::function`, which are expected to be available through included headers or the broader isl C++ header surface.
- Many return and argument types refer to wrapper classes declared in other portions of the file, including `basic_map`, `basic_set`, `fixed_box`, `id`, `id_list`, `set`, `set_list`, `space`, `union_map`, `union_set`, `union_pw_aff`, `union_pw_multi_aff`, `val`, and `val_list`.
- Implementations for these inline declarations are not in this chunk. The declarations must match later definitions exactly or template instantiation/linkage will fail.

## Risks And Failure Modes

- This is generated overload code with a very large API surface. Small signature drift between declarations and later inline definitions can produce hard-to-read template diagnostics or ODR/linkage failures.
- The type encoding is precise but easy to break manually. Swapping `Domain`, `Range`, `Anonymous`, or nested `pair<>` positions can compile in one overload while silently representing the wrong isl tuple shape.
- The private raw-base constructor plus friend-list pattern is central to type safety. Adding public raw constructors would allow arbitrary `isl::*` objects to masquerade as typed wrappers.
- Deleted overloads are intentional guardrails. Removing them can make invalid operations selectable through implicit conversions or anonymous overloads, weakening compile-time checks.
- Several APIs return a less precise or different family by design, such as `multi_aff` operations returning `pw_multi_aff`, `multi_pw_aff`, `multi_union_pw_aff`, or `union_pw_multi_aff` after operations that may introduce piecewise or union behavior. Consumers must not assume closure in the original wrapper type.
- Many operations have multiple overloads across `aff`, `multi_aff`, `pw_aff`, `pw_multi_aff`, `multi_pw_aff`, `multi_union_pw_aff`, and `union_pw_multi_aff`. Ambiguous call sites are possible when values are implicitly constructible across families.
- `std::is_base_of` tag conversions assume user domain/range tag classes form a meaningful inheritance hierarchy. Misusing inheritance in tag types can permit broader conversions than intended.
- `multi_union_pw_aff<Domain, Range>::space()` is declared as returning `typed::space<Range>` while `get_space()` is deleted with `typed::space<Domain, Range>`. This may be intentional generator behavior for multi-union objects, but it is a visible shape oddity that should be checked against the later definition and generated API expectations.
- The chunk starts and ends mid-struct. Per-file reasoning must merge with neighboring chunks before drawing conclusions about the complete APIs of `map<pair<T1, T2>, pair<T1, T2>>` and `pw_multi_aff<pair<Domain2, Range2>, Range>`.

## Unresolved Cross-Chunk References

- Lines before 4369 contain the beginning of `map<pair<T1, T2>, pair<T1, T2>>`, including its constructors, friend list, and earlier map operations.
- Lines after 8608 contain the rest of `pw_multi_aff<pair<Domain2, Range2>, Range>` and later specializations such as wrapped-range and fully wrapped `pw_multi_aff`.
- Later chunks contain the inline definitions for the member functions declared here. This chunk alone cannot confirm which isl C++ base method each wrapper calls.
- Earlier chunks define the full wrappers used as argument and return types here, notably `aff`, `aff_list`, `basic_map`, `basic_set`, `fixed_box`, `id`, and `id_list`.
- Later chunks define or complete wrappers referenced here, notably `set`, `set_list`, `space`, `union_map`, `union_set`, `union_pw_aff`, `union_pw_multi_aff`, `val`, and `val_list`.
- The generator source or script that produced `typed_cpp.h` is outside this chunk, so naming conventions and deleted-overload policy can only be inferred from the declarations visible here.
