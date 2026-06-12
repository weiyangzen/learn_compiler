# Chunk Research: chunk_339f691a3eee_0002

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp.h`
Line range: 6762-15966

## Scope

This chunk covers a large generated-style section of the isl C++ wrapper implementation. It starts inside `isl::ast_expr_op` after the taking-pointer constructor that begins just before the chunk, then implements AST expression operation subtypes, AST node wrappers, list wrappers, map/set wrappers, ID wrappers, and multi-affine wrappers through the beginning of `isl::multi_pw_aff::list()`.

The implementation pattern is consistent: each C++ class owns a raw isl C handle, validates null inputs, temporarily switches isl error handling to the C++ exception mode, calls the corresponding `isl_*` C API, converts failures into `isl::exception`, and returns another RAII wrapper via `manage` or direct construction.

## APIs Covered

### AST expression operation wrappers

- `ast_expr_op` provides type-dispatch helpers `isa_type`, `isa`, and `as`, plus operation argument accessors `arg/get_arg` and `n_arg/get_n_arg`.
- The concrete `ast_expr_op_*` subtypes implemented in this chunk are `access`, `add`, `address_of`, `and`, `and_then`, `call`, `cond`, `div`, `eq`, `fdiv_q`, `ge`, `gt`, `le`, `lt`, `max`, `member`, `min`, `minus`, `mul`, `or`, `or_else`, `pdiv_q`, `pdiv_r`, `select`, `sub`, and `zdiv_r`.
- Each concrete subtype only supplies constructors, copy assignment, `ctx()`, and `operator<<`; operation-specific semantics are inherited from `ast_expr_op` and the underlying `isl_ast_expr` operator type.

### AST node wrappers

- `ast_node` defines `manage`, `manage_copy`, ownership operations (`copy`, `get`, `release`, destructor), runtime subtype helpers, `ctx()`, `map_descendant_bottom_up`, `to_C_str`, `to_list`, and stream output.
- `ast_node_block` adds construction from `ast_node_list` and exposes `children/get_children`.
- `ast_node_for` exposes loop structure: `body`, `cond`, `inc`, `init`, `iterator`, and `is_degenerate`.
- `ast_node_if` exposes `cond`, `then_node`, `else_node`, and `has_else_node`.
- `ast_node_mark` exposes marker `id` and wrapped `node`.
- `ast_node_user` constructs a user node from `ast_expr` and exposes `expr`.

### List wrappers

- `ast_node_list`, `id_list`, and `map_list` implement the standard isl list API pattern: allocation from context and size, construction from one element, optional string parsing, `add`, `at/get_at`, `clear`, `concat`, `drop`, `insert`, `set_at`, `size`, `foreach`, `foreach_scc`, and stream output.
- `id_list` additionally provides overloads that convert `std::string` to `isl::id` for `add`, `insert`, and `set_at`.
- The list callbacks wrap C callback protocols into `std::function` and preserve exceptions through `std::exception_ptr`.

### Basic map and basic set wrappers

- `basic_map` owns `isl_basic_map *` and exposes construction from a string plus a large map/set algebra surface.
- Direct `isl_basic_map_*` calls in this chunk include affine hull, domain/range application, deltas, equality detection, flattening, gist/intersections with basic objects, emptiness/equality/subset predicates, lexicographic min/max, reverse, sample, union with another `basic_map`, and stream output.
- Many `basic_map` overloads promote to `isl::map(*this)` or `isl::union_map(*this)` and delegate to wider-domain APIs. This covers conversions, domain/range products, factor operations, fixed power, tuple metadata, preimages, bounds, subtraction, wrapping, zipping, and union-map interactions.
- `basic_set` similarly owns `isl_basic_set *`, constructs from `point` or string, and directly wraps basic-set C APIs for affine hull, apply to `basic_map`, detect equalities, `dim_max_val`, flatten, gist/intersect/intersect_params with basic sets, emptiness/equality/subset predicates, sample/sample_point, conversion to `set`, union with another `basic_set`, and stream output.
- Many `basic_set` overloads delegate through `isl::set(*this)` or `isl::union_set` for broader set operations and conversions.

### Fixed boxes and IDs

- `fixed_box` wraps `isl_fixed_box *`, including string parsing, validity checks, `offset/get_offset`, `plain_is_equal`, `size/get_size`, `space/get_space`, and stream output.
- `id` wraps `isl_id *`, parses from string, exposes `name/get_name`, `to_list`, stream output, and C++17-only user payload support using `std::any`.
- The C++17 `id(ctx, str, any)`, `try_user<T>`, and `user<T>` APIs depend on `ctx::free_user` being registered as the isl free callback; they reject unrelated raw user pointers.

### ID maps

- `id_to_ast_expr` wraps `isl_id_to_ast_expr *`, supports allocation by context/min size or string parsing, equality, and `set` by `id` or by string key.
- `id_to_id` wraps `isl_id_to_id *`, supports allocation/string parsing, equality, and `set` overloads for `id` and `std::string` key/value combinations.

### Map wrappers

- `map` wraps `isl_map *` and provides direct C API bindings for parsing, affine hull, domain/range application, conversion to basic or union forms, bind operations, coalescing, complement, compute divs, curry/uncurry, deltas, detect equalities, domain/range extraction, domain/range maps and products, flatten variants, foreach over basic maps, gist variants, tuple-id metadata, intersections, bijective/injective/single-valued/equality/subset predicates, lexicographic comparisons and extrema, preimages, products, projections, range lattice/fixed-box queries, reverse, sample, tuple setting, space queries, subtract, list/union conversion, universe, bounds, wrapping, zipping, and stream output.
- Like `basic_map`, several overloads convert to `union_map` for union-domain operations or convert `basic_map`/`basic_set`/`point` arguments into broader `map`/`set` wrappers.

### Multi affine wrappers

- `multi_aff` wraps `isl_multi_aff *`, constructs from `aff`, `space + aff_list`, or string, and exposes arithmetic, constants, conversions, element access, bind operations, domain/identity helpers, range products, floor, gist, tuple metadata, local/nan/parameter predicates, list access, min/max, negation, pullbacks, products, range factorization, scaling, element replacement, tuple setting, size/space, subtraction, domain subtraction, conversions to piecewise/union forms, and zero constructors.
- `multi_id` wraps `isl_multi_id *`, constructs from `space + id_list` or string, and exposes element access, flat/range products, list access, equality, element replacement, size, space, and stream output.
- `multi_pw_aff` begins at line 15378. This chunk covers construction from `aff`, `multi_aff`, `pw_aff`, `space + pw_aff_list`, `pw_multi_aff`, and string, plus ownership operations and initial APIs through `list()`: arithmetic/add constants, conversions to map/multi-aff/set, element access, bind operations, coalesce, domain operations, flat range products, gist/gist_params, tuple-id checks, identity constructors, domain/parameter intersections, nan/parameter predicates, `isa_multi_aff`, and list access. Its implementation continues after this chunk.

## Control Flow

Most functions are straight-line wrappers:

- Validate `ptr` and any owning wrapper arguments with `is_null()`.
- Capture an isl context via `ctx()` or the argument's `ctx()`.
- Instantiate `options_scoped_set_on_error saved_on_error(saved_ctx, exception::on_error)`.
- Call an `isl_*` C function using `copy()` for non-consuming receiver inputs and `release()` for consumed arguments.
- Check the C result: null pointer returns trigger `exception::throw_last_error(saved_ctx)`, negative integer/bool returns trigger the same, and valid handles are returned with `manage(res)`.

The nontrivial control flow appears in callback adapters:

- `ast_node::map_descendant_bottom_up` builds a local `fn_data` with a `std::function` and `std::exception_ptr`; its C lambda wraps the incoming `isl_ast_node *` with `manage`, calls the C++ function, releases the returned wrapper, and stores any thrown exception for rethrow after the isl traversal returns.
- `*_list::foreach` follows the same pattern for void callbacks, returning `isl_stat_error` on C++ exceptions.
- `*_list::foreach_scc` has two callback bridges: a boolean `follows` predicate returning `isl_bool_true/false/error`, and a component callback that receives an owned list wrapper. Exceptions from either bridge are rethrown before checking the isl status code.

There is also overload-control flow through wrapper promotion. For example, `basic_map` delegates many operations to `isl::map(*this)`, `map` delegates union-scope operations to `isl::union_map(*this)`, and `multi_aff` delegates piecewise or union behavior through `isl::pw_multi_aff(*this)` or `isl::multi_union_pw_aff`.

## State And Ownership

- Each wrapper stores one raw pointer member named `ptr`.
- Default constructors set `ptr` to `nullptr`; destructors free non-null handles with the matching `isl_*_free`.
- Copy constructors reject null source wrappers and use the matching `isl_*_copy`.
- Assignment uses copy-and-swap, so ownership changes atomically with respect to C++ exceptions.
- `get()` returns a borrowed pointer, `copy()` returns a new isl-owned copy, and `release()` transfers ownership out and nulls the wrapper.
- Methods declared `const` still often produce modified objects by passing `copy()` of the receiver into the consuming isl C API.
- Arguments passed by value are frequently consumed via `release()`. Arguments passed by const reference are normally inspected or copied by a delegated wrapper call.
- String overloads synthesize `isl::id` or `isl::val` objects using the receiver context, then call the primary owning overload.
- `operator<<` implementations allocate C strings with `isl_*_to_str`, write them to the stream, and free them with `free`.

## Dependencies

- This chunk depends on isl C APIs for AST expressions/nodes, basic maps/sets, fixed boxes, IDs, ID maps, maps, lists, multi-affine expressions, and multi-piecewise affine expressions.
- It depends on C++ wrapper types declared earlier or implemented in other chunks, including `ctx`, `exception`, `options_scoped_set_on_error`, `val`, `space`, `set`, `union_set`, `union_map`, `pw_aff`, `pw_multi_aff`, `multi_val`, `multi_union_pw_aff`, `union_pw_multi_aff`, `point`, `schedule`, and other wrapper classes used for conversions.
- It depends on helper macros `ISL_CPP_TRY` and `ISL_CPP_CATCH_ALL` around callback boundaries.
- It depends on standard C++ library facilities: `std::swap`, `std::function`, `std::exception_ptr`, `std::current_exception`, `std::rethrow_exception`, `std::string`, and, under C++17, `std::any` and `std::optional`.
- It depends on C allocation semantics for strings returned by isl, using `free`.

## Risks And Edge Cases

- `ctx()` methods generally call `isl_*_get_ctx(ptr)` without a local null check. Most public methods check first, but direct calls to `ctx()` on null wrappers can dereference null through the C API.
- Some methods construct `std::string tmp(res)` after C APIs that return `const char *` or `char *` without explicitly checking `res`; this assumes isl returns non-null on success or reports through the context.
- Callback adapters use `manage(arg_0)` when isl gives the callback an owning pointer and `manage_copy` where the C callback receives borrowed pointers. Correctness depends on the exact ownership contract of each isl callback API.
- Methods returning `bool` from isl integer/`isl_bool` results rely on checking `< 0` first, then converting nonzero to `true`.
- Overload delegation can hide failures in conversion constructors such as `isl::map(*this)`, `isl::set(*this)`, or `isl::multi_pw_aff(multi2)`. Those constructors live outside some visible subranges and must preserve the same null/error behavior.
- `id` user payload support only recognizes pointers installed by this C++ wrapper. Raw isl IDs with other user pointers intentionally fail `try_user`/`user`, which may surprise mixed C/C++ API consumers.
- The chunk ends mid-`multi_pw_aff`; any behavior after `list()` is not visible here.

## Unresolved Cross-Chunk References

- The opening of `ast_expr_op` is before this chunk; the taking-pointer constructor and section header start just above line 6762.
- Base declarations, class layouts, static `type` values for subtype checks, and many operator overload declarations are outside this implementation slice.
- `ast_expr`, `ast_expr_id`, and `ast_expr_int` are implemented before this chunk and are referenced by AST-node and expression-operation APIs here.
- `ctx`, `exception`, `options_scoped_set_on_error`, and `ctx::free_user` are defined earlier and are central to all error and user-pointer behavior in this chunk.
- `set`, `union_set`, `union_map`, `pw_aff`, `pw_multi_aff`, `multi_val`, `multi_union_pw_aff`, `union_pw_multi_aff`, and related list wrappers are either implemented before or after this chunk; many visible methods delegate to them.
- The `multi_pw_aff` implementation continues after line 15966, so the complete API surface and stream output for that class must be merged from the next chunk.
