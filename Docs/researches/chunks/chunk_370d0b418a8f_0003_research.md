# Chunk Research: chunk_370d0b418a8f_0003

Source: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp.h`
Line range: 15967-24698

## Scope

This chunk is a generated C++ wrapper implementation slice for isl objects. It starts inside the `isl::multi_pw_aff` implementation and ends inside `isl::set::unshifted_simple_hull()`, so both the opening and closing APIs are incomplete across chunk boundaries.

Major implementation blocks visible in this range:

- Tail of `isl::multi_pw_aff` methods at lines 15967-16472.
- Full `isl::multi_union_pw_aff` implementation at lines 16474-17000.
- Full `isl::multi_val` implementation at lines 17002-17470.
- Full `isl::point` implementation at lines 17472-18266.
- Full `isl::pw_aff` implementation at lines 18268-19679.
- Full `isl::pw_aff_list` implementation at lines 19681-19965.
- Full `isl::pw_multi_aff` implementation at lines 19967-21281.
- Full `isl::pw_multi_aff_list` implementation at lines 21283-21567.
- Full `isl::schedule` implementation at lines 21569-21733.
- Full `isl::schedule_constraints` implementation at lines 21735-22027.
- Full `isl::schedule_node` implementation at lines 22029-22707.
- Full typed schedule-node wrappers: `schedule_node_band`, `schedule_node_context`, `schedule_node_domain`, `schedule_node_expansion`, `schedule_node_extension`, `schedule_node_filter`, `schedule_node_guard`, `schedule_node_leaf`, `schedule_node_mark`, `schedule_node_sequence`, and `schedule_node_set` at lines 22709-23459.
- Beginning and most of `isl::set` implementation at lines 23461-24698.

## APIs And Behavior

### `multi_pw_aff` tail

The visible tail covers arithmetic and composition helpers: `max`, `min`, `neg`, `product`, `pullback`, `range_product`, `scale`, `scale_down`, `sub`, `union_add`, `zero`, tuple-id accessors, `set_at`, `set_range_tuple`, `size`, `space`, and stream output. Direct wrappers call `isl_multi_pw_aff_*` C APIs and return managed C++ objects. Overloads for `aff`, `multi_aff`, `pw_aff`, `pw_multi_aff`, `multi_union_pw_aff`, and `union_pw_multi_aff` usually convert through another wrapper type and delegate rather than calling a separate C API.

### `multi_union_pw_aff`

This block implements ownership helpers (`manage`, `manage_copy`, constructors, assignment, destructor, `copy`, `get`, `release`, `is_null`, `ctx`) and operations for union-valued multi piecewise affine expressions. APIs include arithmetic (`add`, `sub`, `neg`, `union_add`), domain/range operations (`bind`, `domain`, `flat_range_product`, `range_product`, `pullback`), simplification (`coalesce`, `gist`, `gist_params`, intersections), tuple metadata (`range_tuple_id`, `set_range_tuple`, reset), scaling, indexing, list conversion, `zero`, equality, NaN checks, and stream output.

### `multi_val`

`multi_val` mirrors the same RAII wrapper pattern for `isl_multi_val *`. It exposes vector-like value operations: `add`, `sub`, `min`, `max`, `neg`, `product`, `range_product`, element access and mutation, tuple-id metadata, scaling, `space`, `list`, `zero`, equality checks, NaN checks, and `operator<<`.

### `point`

`point` owns an `isl_point *`, but almost all semantic operations are implemented by converting the point to `isl::basic_set(*this)` and delegating to the corresponding `basic_set`, `set`, or `union_set` methods. Visible APIs cover set-like transformations and predicates: hulls, apply, bind, complement, gist, intersect, subset/equality predicates, lexmin/lexmax, lower/upper bounds, parameter projection, preimage, product, sample, stride, subtraction, union, unwrap/wrapping, and conversions to `multi_val`, `set`, `union_set`, list, and stream output. The direct C call in this block is mainly `isl_point_get_multi_val` for `multi_val()`.

### `pw_aff`

`pw_aff` is a large wrapper around `isl_pw_aff *`. It includes constructors from `aff` and string parsing, then many operations:

- Arithmetic and constants: `add`, `sub`, `mul`, `div`, `mod`, `neg`, `scale`, `scale_down`, `max`, `min`, `add_constant`.
- Conversions: `as_aff`, `as_map`, `as_multi_aff`, `as_multi_union_pw_aff`, `as_pw_multi_aff`, `as_set`, `as_union_map`.
- Domain/range manipulation: `bind`, `bind_domain`, `bind_domain_wrapped_domain`, `domain`, `domain_reverse`, `insert_domain`, `intersect_domain`, `intersect_domain_wrapped_domain`, `intersect_domain_wrapped_range`, `pullback`, `reset_range_tuple_id`, `set_range_tuple`, `unbind_params_insert_domain`.
- Comparisons and sets: `eq_set`, `ne_set`, `lt_set`, `le_set`, `gt_set`, `ge_set`, `plain_is_equal`, `plain_is_empty`.
- Analysis: `eval`, `foreach_piece`, `gist`, `gist_params`, `has_range_tuple_id`, `involves_locals`, `involves_nan`, `involves_param`, `isa_aff`, `isa_multi_aff`, `isa_pw_multi_aff`, `max_val`, `min_val`, `params`, `plain_get_val_if_fixed`, `space`, `zero_on_domain`.
- Cross-wrapper overloads delegate to `pw_multi_aff`, `union_pw_aff`, `union_pw_multi_aff`, `multi_pw_aff`, and `multi_union_pw_aff` when the requested type is broader than a scalar `pw_aff`.

### `pw_aff_list` and `pw_multi_aff_list`

The list wrappers manage `isl_pw_aff_list *` and `isl_pw_multi_aff_list *`. They expose list creation from context/count, singleton creation, string parsing, `add`, `at`, `clear`, `concat`, `drop`, `insert`, `set_at`, `size`, and `operator<<`.

Both list types implement callback-heavy `foreach` and `foreach_scc`. `foreach_scc` has two callbacks: a boolean `follows` relation and a component callback receiving a list. Exceptions thrown by C++ callbacks are captured in `std::exception_ptr`, the C callback returns an isl error sentinel, and the wrapper rethrows after the C API returns.

### `pw_multi_aff`

`pw_multi_aff` wraps `isl_pw_multi_aff *` and supports construction from `multi_aff`, `pw_aff`, and strings. Its APIs cover arithmetic, product/range-product/flat-range-product, pullback/preimage, domain operations, gist/intersection/subtraction of domains, piece iteration, list conversion, tuple metadata, scaling, `set_at`, space/size, conversions to `multi_pw_aff` and `union_pw_multi_aff`, and stream output. Many scalar-like overloads convert `aff`, `pw_aff`, or `multi_aff` into `pw_multi_aff` or delegate through `multi_pw_aff`/`multi_union_pw_aff`.

### Scheduling wrappers

`schedule` wraps `isl_schedule *` with construction/parsing, domain/map/root access, creation from domain, pullback by `union_pw_multi_aff`, and stream output.

`schedule_constraints` wraps `isl_schedule_constraints *` with accessors and setters for domain, context, validity, coincidence, proximity, conditional validity, conditional validity condition, and `compute_schedule()`.

`schedule_node` wraps `isl_schedule_node *`. It adds templated subtype helpers `isa_type`, `isa<T>()`, and `as<T>()`, then exposes tree navigation and mutation APIs: ancestor/child traversal, sibling/parent/root, `graft_after`, `graft_before`, inserts for context/filter/guard/mark/partial schedule/sequence/set, ordering, prefix schedule queries, schedule extraction, shared ancestor, depth/children queries, equality, subtree anchoring, and callback traversal/mapping.

Typed schedule-node classes are thin subclasses over `schedule_node`. `schedule_node_band` has meaningful band operations: AST build options, isolate option, member coincidence, `mod`, `n_member`, partial schedule, permutability, scaling, shifting, splitting, tiling, and AST loop type setters for default/atomic/unroll/separate. The other typed wrappers expose their node payloads: context, domain, expansion/contraction, extension, filter, guard, plus stream output for leaf/mark/sequence/set.

### `set` beginning

The `set` block wraps `isl_set *` with construction from `basic_set`, `point`, and string parsing. Visible methods cover most set operations: affine/polyhedral/simple hulls, apply, bind, coalesce, complement, equalities, param dropping/projection, empty/universe constructors, flattening, foreach basic sets and points, gist, identity, indicator function, insert domain, intersections, predicates, lattice tile, lexmin/lexmax and affine forms, lower bounds, min/max multi pw aff and values, params, fixed-value extraction, preimage, product, sampling, list/union conversions, stride, subtract, translation, tuple dimension, unbind params, union, and the start of `unshifted_simple_hull()`.

## Control Flow

Most methods follow a generated wrapper template:

1. Validate `ptr` and any owned arguments with `is_null()`.
2. Capture `ctx()` or the input object's context.
3. Install `options_scoped_set_on_error saved_on_error(saved_ctx, exception::on_error)`.
4. Call the corresponding C API with `copy()` for non-consuming receiver arguments and `release()` for consumed by-value arguments.
5. Check null pointer, negative integer, or isl boolean/stat error returns.
6. Return a C++ wrapper via `manage(res)` or the primitive result.

Delegating overloads are common. For example, a point delegates set-like work to `basic_set(*this)`, scalar `pw_aff` delegates multi-output operations through `pw_multi_aff(*this)`, and `set` delegates union-set-capable overloads through `union_set(*this)`.

Callback wrappers use local data structs containing `std::function` and `std::exception_ptr`. Lambdas translate C++ exceptions into isl error returns and rethrow the captured exception after the C function returns.

## State And Ownership

Every wrapper in this chunk stores a single raw isl pointer named `ptr`. Constructors either take ownership of an `__isl_take` pointer, copy from an existing wrapper, parse from a string, or convert from another wrapper by consuming that wrapper's pointer. Destructors free `ptr` with the matching `isl_*_free` routine. Assignment uses copy-and-swap.

`copy()` returns an owned duplicate, `get()` returns the borrowed raw pointer, and `release()` transfers ownership out and nulls the wrapper. This ownership state is the core invariant of the chunk.

Schedule-node subtype wrappers share the same underlying `isl_schedule_node *` state through inheritance from `schedule_node`; methods that transform band nodes call a generic C API and then use `manage(res).as<schedule_node_band>()` to verify the result still has the expected subtype.

## Dependencies

This chunk depends on:

- isl C APIs for `isl_multi_pw_aff`, `isl_multi_union_pw_aff`, `isl_multi_val`, `isl_point`, `isl_pw_aff`, `isl_pw_aff_list`, `isl_pw_multi_aff`, `isl_pw_multi_aff_list`, `isl_schedule`, `isl_schedule_constraints`, `isl_schedule_node`, and `isl_set`.
- Other C++ wrapper classes in this same header, especially `aff`, `basic_set`, `basic_map`, `ctx`, `fixed_box`, `id`, `id_list`, `map`, `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `set`, `space`, `union_map`, `union_pw_aff`, `union_pw_multi_aff`, `union_set`, `union_set_list`, `val`, and list wrappers.
- Wrapper support utilities defined outside this chunk: `exception::throw_invalid`, `exception::throw_last_error`, `exception::on_error`, `options_scoped_set_on_error`, `ISL_CPP_TRY`, `ISL_CPP_CATCH_ALL`, and `manage` overload declarations.
- Standard C++ library facilities: `std::function`, `std::exception_ptr`, `std::current_exception`, `std::rethrow_exception`, `std::ostream`, `std::string`, and `std::swap`; stream output also calls `free()` on C strings returned by isl.

## Risks And Edge Cases

- The chunk begins and ends mid-implementation. `multi_pw_aff` setup and the completion of `set::unshifted_simple_hull()` are outside this report's range.
- Null validation is generally explicit before C API calls, but `ctx()` methods themselves do not guard `ptr`; callers must pass through methods that validate first.
- Ownership correctness depends on the C API annotations matching the generated use of `copy()`, `get()`, `release()`, `manage()`, and `manage_copy()`. Callback wrappers are especially sensitive because some callbacks consume returned objects while others borrow and copy them.
- By-value wrapper parameters are consumed through `release()`. If a caller passes an object and an exception is thrown after partial ownership transfer, correctness depends on the isl C API and wrapper exception path not leaking or double-freeing.
- `operator<<` implementations allocate strings through `isl_*_to_str`, write them to the stream, and then call `free(str)`. Stream exceptions are not specially handled after string allocation, so exception settings on the stream could theoretically bypass `free`.
- Many overloads silently widen types by constructing `basic_set`, `set`, `union_set`, `pw_multi_aff`, `union_pw_aff`, or `union_pw_multi_aff`; behavior therefore depends on constructors and methods outside the immediate overload body.
- Callback wrappers intentionally rethrow user exceptions after the isl call returns. If isl also records an error, the user exception takes precedence where `eptr` is checked first.
- Schedule-node subtype methods rely on `as<T>()` runtime type checks. A C API behavior change that returns a different node type would become a thrown invalid-subtype exception.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `multi_pw_aff` and likely the class declarations and helper definitions used by this tail.
- The next chunk contains the rest of `set::unshifted_simple_hull()` and later `set` APIs not visible here.
- Delegated methods on `basic_set`, `union_set`, `union_pw_aff`, `union_pw_multi_aff`, `multi_aff`, `map`, and related wrapper classes are outside this chunk; this report records only that delegation occurs.
- Macro and utility behavior for exception bridging and error-option scoping is not defined in this range.
