# Chunk Research: chunk_703339a620bd_0003

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/isl-noexceptions.h`
Line range: 18226-22987

## Scope

This chunk is the final implementation slice of the generated C++ no-exceptions wrapper for isl. It begins in the implementation of schedule-node subclass wrappers, then covers complete wrapper implementations for `isl::set`, `isl::set_list`, `isl::space`, `isl::union_access_info`, `isl::union_flow`, `isl::union_map`, `isl::union_pw_aff`, `isl::union_pw_aff_list`, `isl::union_pw_multi_aff`, `isl::union_set`, `isl::union_set_list`, `isl::val`, and `isl::val_list`. It ends by closing `namespace isl` and the `ISL_CPP_CHECKED` include guard.

The chunk is mostly generated one-to-one glue from C++ value-like RAII classes to the underlying C isl API. The visible control model is consistent: copy the receiver for non-mutating C++ member calls that consume an isl object, release by-value arguments into C calls that take ownership, wrap returned C pointers or status values through `manage`, and free owned pointers in destructors.

## APIs And Classes

### Schedule Node Subclasses

The visible opening starts inside `schedule_node_filter` construction and then implements small derived wrappers for several `isl_schedule_node` kinds:

- `schedule_node_filter`: pointer constructor, copy-swap assignment, `ctx()`, `filter()`, `get_filter()`, and stream output via `isl_schedule_node_to_str`.
- `schedule_node_guard`: default/copy/pointer constructors, assignment, `ctx()`, `guard()`, `get_guard()`, and stream output.
- `schedule_node_leaf`: default/copy/pointer constructors, assignment, `ctx()`, and stream output.
- `schedule_node_mark`: default/copy/pointer constructors, assignment, `ctx()`, `id()`, `get_id()`, and stream output.
- `schedule_node_sequence` and `schedule_node_set`: default/copy/pointer constructors, assignment, `ctx()`, and stream output.

These subclasses do not own separate C pointer types. They inherit the `schedule_node` pointer state and call `isl_schedule_node_*` accessors against `get()`.

### `isl::set`

`isl::set` is the largest visible wrapper in this chunk. It defines `manage(isl_set *)`, `manage_copy(isl_set *)`, RAII constructors, copy construction through `copy()`, destructor through `isl_set_free`, `get()`, `release()`, `is_null()`, and `ctx()`.

Visible construction and conversion APIs include:

- Construction from `isl::basic_set`, `isl::point`, `isl::union_set`, and string parsing with `isl_set_read_from_str`.
- Static factories `empty(isl::space)` and `universe(isl::space)`.
- Conversion or extraction methods such as `as_pw_multi_aff()`, `as_set()`, `to_union_set()`, `to_list()`, `unwrap()`, `identity()`, `translation()`, `params()`, `space()`, and tuple accessors.

Visible set operations and transformations include:

- Constraint and dimension manipulation: `add_constraint`, `add_dims`, `insert_dims`, `drop_constraints_involving_dims`, `eliminate`, `remove_dims`, `project_out`, `project_out_all_params`, and `project_out_param`.
- Hull and simplification operations: `affine_hull`, `convex_hull`, `polyhedral_hull`, `simple_hull`, `unshifted_simple_hull`, `coalesce`, `detect_equalities`, `flatten`, `remove_divs`, `remove_redundancies`, and `sample`.
- Algebra and relational operations: `apply`, `bind`, `complement`, `gist`, `gist_params`, `intersect`, `intersect_params`, `product`, `subtract`, and `unite`.
- Bounds and optimization: `dim_min`, `dim_max`, `dim_min_val`, `dim_max_val`, `lexmin`, `lexmax`, `lexmin_pw_multi_aff`, `lexmax_pw_multi_aff`, `lower_bound`, `lower_bound_si`, `lower_bound_val`, `upper_bound`, `upper_bound_val`, `max_val`, `min_val`, `max_multi_pw_aff`, and `min_multi_pw_aff`.
- Preimages and affine construction: `preimage` overloads for `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, and `union_pw_multi_aff`, plus `pw_multi_aff_on_domain`.
- Metadata APIs: dimension ids/names, tuple ids/names, stride, fixed values, `simple_fixed_box_hull`, and `basic_set_list`.

Visible predicates include `contains`, `dim_has_any_lower_bound`, `has_equal_space`, `involves_dims`, `involves_locals`, `is_bounded`, `is_disjoint`, `is_empty`, `is_equal`, `is_params`, `is_singleton`, `is_strict_subset`, `is_subset`, `is_wrapping`, and `isa_set`.

Several overloads delegate through wider wrapper types instead of directly calling C APIs. For example `set::apply(const union_map &)`, `contains`, `compute_divs`, `every_set`, `foreach_set`, `identity_union_pw_multi_aff`, `set_list`, and `intersect`/`subtract`/`unite` overloads involving `union_set`, `basic_set`, or `point` convert to `isl::union_set` or `isl::set` and reuse those implementations.

### List Wrappers

`set_list`, `union_pw_aff_list`, `union_set_list`, and `val_list` follow the same generated list pattern:

- `manage` and `manage_copy`.
- Default, copy, raw-pointer, allocation, singleton-element, and string constructors.
- Copy-swap assignment, destructor, `copy()`, `get()`, `release()`, `is_null()`, and `ctx()`.
- `add`, `at`, `get_at`, `clear`, `concat`, `drop`, `insert`, `size`, `foreach`, and stream output.

`val_list` adds convenience overloads for `long` in `add(long)` and `insert(pos, long)`, creating `isl::val(ctx(), value)` before delegating.

### `isl::space`

`isl::space` wraps `isl_space *` and exposes the core space construction and metadata API:

- Constructors allocate map or set spaces through `isl_space_alloc` and `isl_space_set_alloc`.
- Dimension and tuple mutation APIs include `add_dims`, `add_named_tuple`, `add_unnamed_tuple`, `add_param`, `drop_dims`, `set_dim_id`, `set_domain_tuple`, `set_range_tuple`, `set_tuple_id`, and `set_from_params`.
- Domain/range transformations include `domain`, `range`, `curry`, `uncurry`, `wrap`, `unwrap`, `reverse`, `range_reverse`, `flatten_domain`, `flatten_range`, `product`, `map_from_set`, and `map_from_domain_and_range`.
- Constructors for affine/vector objects include `multi_aff`, `multi_aff_on_domain`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `param_aff_on_domain`, `identity_multi_aff_on_domain`, `identity_multi_pw_aff_on_domain`, `identity_pw_multi_aff_on_domain`, `zero_aff_on_domain`, `zero_multi_aff`, `zero_multi_pw_aff`, `zero_multi_union_pw_aff`, and `zero_multi_val`.
- Static factories include `params_alloc(ctx, nparam)` and `unit(ctx)`.
- Metadata and predicates include dimension count, dimension ids, tuple ids/names, `find_dim_by_id`, `has_*_tuple_id`, `has_equal_tuples`, `has_tuple_id`, `has_tuple_name`, `is_equal`, `is_params`, `is_set`, and `is_wrapping`.

String overloads construct `isl::id(ctx(), string)` and delegate to the id-taking overload.

### Dependence Analysis Wrappers

`union_access_info` wraps `isl_union_access_info *`:

- It can be built from a sink `isl::union_map`.
- `compute_flow()` produces `isl::union_flow`.
- Mutators `set_kill`, `set_may_source`, `set_must_source`, `set_schedule`, and `set_schedule_map` copy the receiver and release the new input into isl.

`union_flow` wraps `isl_union_flow *` and exposes accessors for `full_may_dependence`, `full_must_dependence`, `may_dependence`, `may_no_source`, `must_dependence`, and `must_no_source`, each with matching `get_*` aliases.

### `isl::union_map`

`union_map` wraps `isl_union_map *` and supports construction from `basic_map`, `map`, or string. Static factories include `empty(ctx)`, `from(multi_union_pw_aff)`, `from(union_pw_multi_aff)`, `from_domain`, `from_range`, and `from_domain_and_range`.

Visible operations cover:

- Conversions: `as_map`, `as_multi_union_pw_aff`, `as_union_pw_multi_aff`, `domain`, `range`, `deltas`, `params`, `space`, `map_list`, `wrap`, and stream output.
- Algebra and relation transformations: `apply_domain`, `apply_range`, `bind_range`, `coalesce`, `compute_divs`, `curry`, `uncurry`, `detect_equalities`, `domain_map`, `domain_product`, `eq_at`, `fixed_power`, `flat_range_product`, `gist`, `gist_domain`, `gist_params`, `gist_range`, `intersect`, `intersect_domain`, `intersect_range`, `intersect_params`, factor intersections, `lexmin`, `lexmax`, `polyhedral_hull`, `product`, `project_out_all_params`, `range_product`, `range_reverse`, `reverse`, `subtract`, `subtract_domain`, `subtract_range`, `unite`, `universe`, and `zip`.
- Preimage overloads for domain and range using `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, or `union_pw_multi_aff`.
- Predicates: `is_bijective`, `is_disjoint`, `is_empty`, `is_equal`, `is_injective`, `is_single_valued`, `is_strict_subset`, `is_subset`, and `isa_map`.

`every_map` and `foreach_map` adapt `std::function` callbacks to isl callback signatures.

### Union Piecewise-Affine Wrappers

`union_pw_aff` wraps `isl_union_pw_aff *` and supports construction from `aff`, `pw_aff`, string, or `union_set` plus `val`. It exposes direct C-backed operations such as `add`, `bind(id)`, `coalesce`, `domain`, `empty(space)`, `foreach_pw_aff`, `gist`, `intersect_domain`, `intersect_params`, `pullback`, `space`, `sub`, `subtract_domain`, `to_list`, and `union_add`.

Many `union_pw_aff` methods intentionally delegate to `multi_union_pw_aff` or `union_pw_multi_aff` by constructing a temporary wrapper from `*this`. This handles vector-like operations and conversions such as `add(multi_union_pw_aff)`, `add(union_pw_multi_aff)`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_union_map`, `at`, `bind(multi_id)`, `dim`, `extract_pw_multi_aff`, `flat_range_product`, `has_range_tuple_id`, `involves_locals`, `involves_nan`, `isa_pw_multi_aff`, `list`, `neg`, `plain_is_empty`, `plain_is_equal`, `preimage_domain_wrapped_domain`, `pw_multi_aff_list`, range factor/product methods, range tuple mutation, scaling, `set_at`, `size`, and union-add overloads.

`union_pw_multi_aff` wraps `isl_union_pw_multi_aff *` and supports construction from `union_set`, `multi_aff`, `pw_multi_aff`, `union_map`, `union_pw_aff`, or string. Visible APIs include `add`, `add_pw_multi_aff`, `apply`, conversions to `multi_union_pw_aff`, `pw_multi_aff`, and `union_map`, `coalesce`, `domain`, `empty(space)`, `empty(ctx)`, `extract_pw_multi_aff`, `flat_range_product`, `gist`, domain intersections, `intersect_params`, predicates for locals and single `pw_multi_aff` shape, `plain_is_empty`, preimage/pullback, `pw_multi_aff_list`, range factor/product, `space`, `sub`, `subtract_domain`, and `union_add`.

### `isl::union_set`

`union_set` wraps `isl_union_set *` and supports construction from `basic_set`, `point`, `set`, or string. It exposes standard union-set operations:

- `affine_hull`, `apply`, `as_set`, `coalesce`, `compute_divs`, `detect_equalities`, `empty(ctx)`, `gist`, `gist_params`, `identity`, `identity_union_pw_multi_aff`, `intersect`, `intersect_params`, `lexmin`, `lexmax`, `params`, `polyhedral_hull`, `preimage`, `sample_point`, `set_list`, `space`, `subtract`, `to_list`, `unite`, `universe`, and `unwrap`.
- Predicates include `contains`, `is_disjoint`, `is_empty`, `is_equal`, `is_strict_subset`, `is_subset`, and `isa_set`.
- `every_set`, `foreach_point`, and `foreach_set` adapt C callbacks to C++ `std::function`.

### `isl::val`

`val` wraps `isl_val *` and supports construction from `ctx` plus signed long or string. It exposes scalar arithmetic, comparisons, predicates, factories, and conversion:

- Arithmetic and normalization: `abs`, `add`, `ceil`, `div`, `floor`, `gcd`, `inv`, `max`, `min`, `mod`, `mul`, `neg`, `pow2`, `sub`, `trunc`, and `to_list`.
- Comparisons and numeric accessors: `abs_eq`, `cmp_si`, `den_si`, `num_si`, `sgn`, `eq`, `ne`, `ge`, `gt`, `le`, and `lt`.
- Predicates: `is_divisible_by`, `is_infty`, `is_int`, `is_nan`, `is_neg`, `is_neginfty`, `is_negone`, `is_nonneg`, `is_nonpos`, `is_one`, `is_pos`, `is_rat`, and `is_zero`.
- Factories: `infty`, `int_from_ui`, `nan`, `neginfty`, `negone`, `one`, and `zero`.

Most binary operations have `long` convenience overloads that create a same-context `isl::val` and delegate to the pointer-owning overload.

## Control Flow

The dominant control flow is straight-line wrapper forwarding:

1. A C++ member method is called on a wrapper object.
2. The receiver is either passed as `get()` for borrowed C APIs or `copy()` for C APIs that consume their first argument.
3. By-value wrapper parameters are released with `release()` when passed to C APIs that take ownership.
4. Raw C return values are wrapped with `manage`, returning a new C++ RAII object or status wrapper.

Copy assignment uses copy-swap across the visible wrappers: the parameter is taken by value, `ptr` is swapped, and the old pointer is freed when the temporary is destroyed. `release()` transfers ownership out and nulls the source pointer. Destructors guard `if (ptr)` before calling the matching `isl_*_free`.

Callback-based APIs have a repeated adapter pattern. A stack `fn_data` struct stores the `std::function`; a non-capturing lambda casts the `void *` user data back to that struct, wraps the isl callback argument, calls the C++ function, then returns `stat.release()` or `boolean.release()` to isl. This pattern appears in `set::foreach_basic_set`, `set::foreach_point`, all list `foreach` methods, `union_map::every_map`, `union_map::foreach_map`, `union_pw_aff::foreach_pw_aff`, `union_set::every_set`, `union_set::foreach_point`, and `union_set::foreach_set`.

Stream output has a repeated branch: call `isl_*_to_str`, set `std::ios_base::badbit` if the returned `char *` is null, otherwise write the C string and free it with `free`.

## State And Ownership

- Each wrapper owns a single raw isl pointer named `ptr`; the pointer may be null after default construction or `release()`.
- `copy() const &` calls the matching `isl_*_copy` and returns an owning `__isl_give` pointer.
- `get() const` returns a borrowed `__isl_keep` pointer.
- `release()` returns the owned raw pointer and sets the wrapper to null.
- Constructors from other wrapper objects generally consume their by-value argument with `release()`, preserving isl's ownership annotations.
- Methods marked `const` are value-style operations, not in-place mutation. They copy the receiver before calling consuming C functions.
- Status-like return types `boolean`, `stat`, and `size` are small wrapper types defined earlier in the same file. This chunk repeatedly returns them through `manage(res)`.
- Context-sensitive convenience overloads construct ids or values with `ctx()`, so they depend on the receiver having a non-null pointer and a valid isl context.

## Dependencies

- This chunk depends on the class declarations and helper wrappers defined earlier in `isl-noexceptions.h`, including `ctx`, `boolean`, `stat`, `size`, `id`, `basic_set`, `basic_map`, `map`, `union_map`, `union_set`, affine wrappers, list wrappers, and schedule-node base wrappers.
- It depends directly on the C isl API and ownership conventions exposed by included isl headers: `isl_set_*`, `isl_space_*`, `isl_union_map_*`, `isl_union_set_*`, `isl_union_pw_aff_*`, `isl_union_pw_multi_aff_*`, `isl_val_*`, and related list/dependence APIs.
- It uses C++ standard library pieces declared earlier in the header: `std::swap`, `std::string`, `std::function`, `std::ostream`, and `std::ios_base::badbit`.
- Stream output uses C allocation semantics from isl string APIs and releases with `free`.
- The entire chunk is inside the `ISL_CPP_CHECKED` conditional region and `namespace isl`, both opened before this range.

## Risks And Invariants

- Null-pointer risk is visible across the whole chunk. Most methods call `get()`, `copy()`, or `ctx()` without checking `is_null()`, so callers must not invoke ordinary operations on default-constructed or released wrappers.
- Ownership correctness is critical. Passing a borrowed pointer to `manage` where `manage_copy` is required, or failing to `release()` an owned by-value argument into a consuming C API, would cause leaks, double frees, or use-after-free. The generated patterns distinguish these cases carefully in callbacks such as `every_map`/`every_set`, which use `manage_copy`, versus `foreach_*`, which use `manage` for callback arguments supplied with transfer semantics.
- The no-exceptions contract means errors propagate as null isl pointers, `boolean`/`stat` values, or stream `badbit`; constructors and member functions do not throw C++ exceptions on isl failure.
- String getters such as `set::dim_name`, `set::tuple_name`, and `space::tuple_name` construct `std::string tmp(res)` without checking `res` for null. Invalid dimensions or unnamed tuples may therefore be unsafe unless the underlying isl API guarantees a non-null result in the caller's situation.
- `operator<<` calls `free(str)` after successful `isl_*_to_str`; this assumes all isl string APIs in this chunk allocate with the C allocator compatible with `free`.
- Callback adapters store the user `std::function` on the stack and pass its address to isl. This is safe only because the relevant isl callback APIs are synchronous and do not retain the callback data pointer after returning.
- Long convenience overloads use `ctx()` from the receiver. If the receiver is null, these overloads fail before reaching the underlying arithmetic or id-setting operation.
- The visible chunk ends the namespace and include guard. Any generated edit in this region must preserve the final `} // namespace isl` and `#endif /* ISL_CPP_CHECKED */`.

## Unresolved Cross-Chunk References

- The `schedule_node_filter` copy constructor begins before line 18226; this chunk starts inside that implementation.
- The base classes and declarations for all wrappers are earlier in the file. This chunk shows implementations but not the class declarations, overload sets, enum definitions, or helper types.
- Earlier wrapper families such as `aff`, `map`, `basic_set`, `multi_union_pw_aff`, `pw_multi_aff`, and `schedule_node` are referenced heavily but implemented outside this chunk.
- The `ISL_CPP_CHECKED` conditional and `namespace isl` opening are outside the requested range.
- The generated source of this header, if any, is not visible here. This report describes the checked-in generated output only.
- The underlying C isl function contracts determine details such as callback argument ownership and nullability of string getters; those contracts are referenced by naming the C functions but are not defined in this chunk.
