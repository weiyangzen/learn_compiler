# Chunk Research: chunk_6e68df4cfd8b_0002

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp-checked.h`  
Line range: 5946-16251

## Scope

This chunk is a large generated inline implementation region for `isl::checked` C++ wrappers around isl C handles. It starts mid-file in the AST expression operator area, then covers AST nodes/lists, `basic_map`, `basic_set`, ids and id maps, `map`, multi-affine/value types, points, piecewise affine types, schedule objects, and the beginning of `schedule_node`. The chunk ends inside `schedule_node::prefix_schedule_union_map()`, so schedule-node APIs continue in the next chunk.

## APIs Covered

### AST Expression Operator Wrappers

The beginning of the chunk completes `ast_expr_op` and then implements many operation subtype wrappers:

- `ast_expr_op`: copy/swap assignment, type predicates `isa_type<T>()`, `isa<T>()`, subtype cast `as<T>()`, context access, argument access via `arg()`/`get_arg()`, argument count via `n_arg()`/`get_n_arg()`, and stream printing through `isl_ast_expr_to_str`.
- Operator subtypes: `ast_expr_op_access`, `ast_expr_op_add`, `ast_expr_op_address_of`, `ast_expr_op_and`, `ast_expr_op_and_then`, `ast_expr_op_call`, `ast_expr_op_cond`, `ast_expr_op_div`, `ast_expr_op_eq`, `ast_expr_op_fdiv_q`, `ast_expr_op_ge`, `ast_expr_op_gt`, `ast_expr_op_le`, `ast_expr_op_lt`, `ast_expr_op_max`, `ast_expr_op_member`, `ast_expr_op_min`, `ast_expr_op_minus`, `ast_expr_op_mul`, `ast_expr_op_or`, `ast_expr_op_or_else`, `ast_expr_op_pdiv_q`, `ast_expr_op_pdiv_r`, `ast_expr_op_select`, `ast_expr_op_sub`, and `ast_expr_op_zdiv_r`.
- Each subtype is mostly a thin wrapper over the base `isl_ast_expr *`: constructors, assignment, `ctx()`, and `operator<<` using `isl_ast_expr_to_str`.

### AST Node Wrappers

`ast_node` is a full owning wrapper over `isl_ast_node *`, with:

- `manage()` and `manage_copy()` helpers.
- RAII state: default null construction, owning construction, copy construction through `copy()`, copy-and-swap assignment, destructor freeing with `isl_ast_node_free`, `copy()`, `get()`, `release()`, and `is_null()`.
- Type tests and subtype conversion through `isa_type<T>()`, `isa<T>()`, and `as<T>()`, using `isl_ast_node_get_type()` and `isl_die()` on invalid casts.
- Tree transformation with `map_descendant_bottom_up(std::function<ast_node(ast_node)>)`.
- String/code/list conversions: `to_C_str()` and `to_list()`.
- Stream printing with `isl_ast_node_to_str`.

Subtype wrappers in this chunk include:

- `ast_node_block`: `children()`/`get_children()`.
- `ast_node_for`: `body`, `cond`, `inc`, `init`, `iterator`, plus `is_degenerate()`.
- `ast_node_if`: condition, then/else nodes, and `has_else_node()`.
- `ast_node_mark`: marker `id()` and wrapped `node()`.
- `ast_node_user`: user expression `expr()`.

`ast_node_list` is a list container wrapper over `isl_ast_node_list *`, with allocation/from-element constructors, RAII ownership, `add`, `at`, `clear`, `concat`, `drop`, `insert`, `set_at`, `size`, `foreach`, `foreach_scc`, and stream output.

### Basic Map and Basic Set

`basic_map` wraps `isl_basic_map *` and exposes a very broad API. Some methods call basic-map-specific C functions, while many widen to `isl::checked::map(*this)` and delegate to the richer `map` overload set.

Main visible `basic_map` groups:

- Ownership/context/printing: RAII helpers, `ctx()`, `is_null()`, stream output via `isl_basic_map_to_str`.
- Algebra and shape: `affine_hull`, `polyhedral_hull`, `unshifted_simple_hull`, `detect_equalities`, `flatten`, `flatten_domain`, `flatten_range`, `reverse`, `sample`, `wrap`, `zip`, `curry`, `uncurry`.
- Domain/range operations: `domain`, `range`, `apply_domain`, `apply_range`, `domain_product`, `range_product`, factor/reverse variants, tuple id/dim access, tuple setters, range lattice/fixed-box helpers.
- Set/map composition: `intersect`, `unite`, `subtract`, `gist`, `gist_domain`, `gist_range`, `gist_params`, `intersect_domain`, `intersect_range`, `intersect_params`.
- Conversion and extraction: `as_map`, `as_pw_multi_aff`, `as_multi_union_pw_aff`, `to_union_map`, `to_list`, `map_list`, `domain_map`, `range_map`.
- Queries: emptiness, equality, subset, strict subset, disjointness, bijective/injective/single-valued checks, `isa_map`, `has_domain_tuple_id`, `has_range_tuple_id`, counts.
- Bounds and preimages: `eq_at`, lex comparisons, `lexmax`, `lexmin`, lower/upper bounds, preimage domain/range over affine and piecewise affine wrappers.

`basic_set` mirrors this style for `isl_basic_set *`, with direct basic-set operations and many delegations through `isl::checked::set(*this)`. Main groups include:

- Hulls/equality/emptiness/subset/disjointness/singleton/wrapping checks.
- `apply`, `bind`, `coalesce`, `complement`, `compute_divs`, `flatten`, `identity`, `indicator_function`, `insert_domain`.
- `intersect`, `unite`, `subtract`, `gist`, parameter operations, projections, bounds, lattice/fixed-box helpers, sampling, point/list conversion, wrapping/unwrapping, product, translation.
- Numeric helpers such as `dim_max_val`, `dim_min_val`, `max_val`, `min_val`, `stride`, and fixed-value conversions.

### Fixed Boxes, Ids, and Id Maps

`fixed_box` wraps `isl_fixed_box *` and exposes validity/equality queries plus `offset()`, `size()`, and `space()` accessors.

`id` wraps `isl_id *` with `name()`/`get_name()`, `to_list()`, and conditional C++ user-pointer helpers under `#if __cplusplus >= 201703L`:

- `try_user<T>()` returns `std::optional<T>` only if the isl id has a user pointer, the free hook is `ctx::free_user`, and `std::any_cast<T>` succeeds.
- `user<T>()` raises isl errors via `isl_die()` if the user pointer is missing, not attached by this C++ interface, or not of the requested type.

`id_list` is a list wrapper with standard list operations and overloads that construct ids from `std::string`.

`id_to_ast_expr` and `id_to_id` are map-like wrappers with equality and `set()` operations. They include convenience overloads that convert string keys and values to `id` using the wrapper context.

### Map and Map List

`map` wraps `isl_map *` and is the central overload target for many `basic_map` calls. The visible API covers:

- Static constructors: `empty(space)` and `universe(space)`.
- Algebra/composition: apply domain/range, bind domain/range, coalesce, complement, compute divs, curry/uncurry, deltas, domain/range factorization, domain/range products, reverse, product, fixed powers, union, subtraction, hulls, equality detection.
- Domain/range access: `domain`, `range`, tuple ids/dims, tuple setters, range lattice/simple fixed boxes, domain/range maps, wrapping, zipping.
- Intersections: with map/basic_map/union_map, domain/range set-like constraints, wrapped-domain variants, factor-domain/range variants, params.
- Queries: empty/equal/subset/strict-subset/disjoint/bijective/injective/single-valued, tuple id presence, count, `isa_map`.
- Bounds/preimage/conversion: `eq_at`, lex comparisons, lexmin/lexmax, lower/upper bounds, preimage domain/range, `as_pw_multi_aff`, `as_multi_union_pw_aff`, `as_union_pw_multi_aff`, `to_union_map`, `to_list`, `map_list`.
- Iteration: `foreach_basic_map` and `foreach_map`.

`map_list` is the usual generated list wrapper for `isl_map_list *`, with RAII management, `add`, `at`, `clear`, `concat`, `drop`, `insert`, `set_at`, `foreach`, `foreach_scc`, `size`, and stream output.

### Multi Affine, Multi Id, Multi Piecewise Affine, Multi Union Piecewise Affine, Multi Val

`multi_aff` wraps `isl_multi_aff *`. It includes scalar/vector arithmetic, conversion to maps/sets/piecewise/union forms, access and replacement of elements, domain/range transformations, products, pullbacks, range tuple metadata, scale/scale_down, bind/unbind, identity and zero factories, piece iteration through delegated `pw_multi_aff`, and compatibility overloads for `aff`, `multi_pw_aff`, `pw_multi_aff`, `multi_union_pw_aff`, and `union_pw_multi_aff`.

`multi_id` wraps `isl_multi_id *` with element access/replacement, list conversion, flat/range products, equality, size, and space access.

`multi_pw_aff` wraps `isl_multi_pw_aff *` and provides many of the same operations as `multi_aff`, specialized for piecewise affine ranges: arithmetic, constants, map/set conversion, bind/domain operations, domain intersection/subtraction, gist, range products, pullbacks, min/max, tuple metadata, list conversion, and conversions to `multi_aff`, `multi_union_pw_aff`, and `union_pw_multi_aff`.

`multi_union_pw_aff` wraps `isl_multi_union_pw_aff *` and operates over union domains/ranges: add/sub/union_add, bind, coalesce, domain/gist/intersection, pullback, range product, scale/scale_down, range tuple metadata, element access, list conversion, and zero construction.

`multi_val` wraps `isl_multi_val *` for vector values: add/sub/max/min/product/range product, element access/replacement, range tuple metadata, equality, NaN query, scale/scale_down, list and space access, and zero construction.

### Point and Piecewise Affine Types

`point` wraps `isl_point *`, but most of its API delegates through `isl::checked::basic_set(*this)`. It therefore behaves like a singleton basic set for set algebra, hulls, bounds, conversion, sampling, wrapping, list conversion, tuple dimensions, and parameter operations. Direct point-specific access includes `multi_val()`/`get_multi_val()`.

`pw_aff` wraps `isl_pw_aff *` and exposes:

- Arithmetic and comparisons: add/sub/mul/div/tdiv/mod/min/max/neg/ceil/floor/cond, constants, union_add, equality and relational set builders.
- Conversion: `as_aff`, `as_map`, `as_set`, `as_multi_aff`, `as_pw_multi_aff`, union conversions, list conversions.
- Domain/range operations: bind, domain, domain reverse, intersection/subtraction, gist, params, pullback, preimage, range product/factors, tuple metadata, insert domain.
- Evaluation and analysis: `eval(point)`, min/max values, piece counts, NaN/local/parameter involvement, plain equality/emptiness, subtype checks.
- Overload widening to `pw_multi_aff`, `multi_pw_aff`, `union_pw_aff`, and `union_pw_multi_aff`.

`pw_aff_list` is the generated list wrapper for `isl_pw_aff_list *`.

`pw_multi_aff` wraps `isl_pw_multi_aff *` and mirrors `multi_pw_aff`/`pw_aff` behavior for multi-dimensional piecewise affine expressions. It covers arithmetic, constants, conversion, domain operations, gist, intersection/subtraction, piece iteration, subtype checks, min/max, products, pullbacks, range metadata, scaling, list conversion, and zero/factory helpers. `pw_multi_aff_list` is the corresponding list wrapper.

### Schedule and Schedule Constraints

`schedule` wraps `isl_schedule *` with:

- `domain()`/`get_domain()`.
- Static `from_domain(union_set)`.
- `map()`/`get_map()`.
- `pullback(union_pw_multi_aff)`.
- `root()`/`get_root()`.
- Stream output.

`schedule_constraints` wraps `isl_schedule_constraints *` with:

- Constraint getters: coincidence, conditional validity, conditional validity condition, context, domain, proximity, validity, plus `get_` aliases.
- Static `on_domain(union_set)`.
- `compute_schedule()`.
- Setters for coincidence, conditional validity, context, proximity, and validity.
- Stream output.

### Schedule Node Start

The chunk begins `schedule_node` implementation:

- RAII and subtype helpers: `is_null()`, `isa_type<T>()`, `isa<T>()`, `as<T>()`, `ctx()`.
- Tree navigation: `ancestor`, `ancestor_child_position`, `child`, `child_position`, `first_child`, parent/sibling/child presence checks, `next_sibling`, `parent`, `n_children`.
- Traversal/callback APIs: `every_descendant`, `foreach_ancestor_top_down`, `foreach_descendant_top_down`, `map_descendant_bottom_up`.
- Constructors/factories: `from_domain`, `from_extension`.
- Tree editing: `graft_after`, `graft_before`, `insert_context`, `insert_filter`, `insert_guard`, `insert_mark`, `insert_partial_schedule`, `insert_sequence`, `insert_set`, `order_after`, `order_before`.
- Queries and schedule extraction: `is_equal`, `is_subtree_anchored`, `prefix_schedule_multi_union_pw_aff()`/`get_prefix_schedule_multi_union_pw_aff()`.

The range ends at the declaration body of `prefix_schedule_union_map()`, so that method and subsequent schedule node subtypes are unresolved in this chunk.

## Control Flow

Most functions are one of four generated patterns:

- Direct C API wrapper: call an `isl_*` function with `copy()`, `get()`, or released arguments, then wrap the result with `manage(res)`.
- Delegating overload: convert `*this` to a more general wrapper, such as `map`, `set`, `pw_multi_aff`, `union_pw_aff`, or `union_pw_multi_aff`, and call the corresponding overload there.
- Convenience overload: convert `long` to `val`, `std::string` to `id`, or narrower objects such as `basic_set`/`point` to `set`, then call the primary overload.
- Callback adapter: store a `std::function` in a local data struct, pass a non-capturing lambda to isl C APIs, convert callback arguments with `manage()` or `manage_copy()`, and release wrapper return values back to isl.

There is very little branching. Branches appear in null/type checks for `isa_type()`/`as()`, stream operators on string allocation failure, `id::try_user()`/`id::user()`, and callback return handling through wrapper `release()`.

## State and Ownership

Each wrapper owns a raw isl pointer named `ptr`. The state model is consistent:

- Default constructors store `nullptr`.
- Owning constructors take `__isl_take` pointers.
- Copy constructors use C-level `isl_*_copy`.
- Assignment uses copy-and-swap.
- Destructors free non-null pointers through the matching `isl_*_free`.
- `copy()` returns a new owned C pointer, `get()` returns a borrowed pointer, and `release()` transfers ownership out and nulls the wrapper.

Many APIs are `const` but still return transformed copies by passing `copy()` to C functions. Parameters that are consumed by isl are accepted by value and passed with `release()`. Parameters that are not consumed are usually accepted by `const &` and forwarded through conversions or borrowed `get()` calls.

`boolean`, `stat`, and `size` are checked wrapper value types around isl result codes/counts. They are constructed through `manage(res)`, including null/error states from isl.

## Dependencies

Visible dependencies include:

- isl C APIs for AST expressions/nodes/lists, basic maps/sets, fixed boxes, ids, id maps, maps/lists, affine/multi-affine/value/piecewise types, points, schedules, schedule constraints, and schedule nodes.
- isl ownership annotations/macros such as `__isl_take`, `__isl_keep`, `__isl_give`, and error handling through `isl_die`, `isl_error_invalid`.
- C memory management for strings returned by isl: `free(str)` and `free(res)`.
- C++ standard library: `std::swap`, `std::ostream`, `std::ios_base::badbit`, `std::string`, `std::function`, and, under C++17, `std::any` plus `std::optional`.
- Earlier and later wrapper declarations in the same header for types heavily referenced here: `ctx`, `val`, `space`, `set`, `union_set`, `union_set_list`, `union_map`, `aff`, `pw_aff`, `pw_multi_aff`, `union_pw_aff`, `union_pw_multi_aff`, `multi_*` wrappers, and schedule node subtype declarations.

## Risks and Edge Cases

- Invalid subtype casts call `isl_die()` and return a default wrapper in the error expression. Callers relying on exceptions will not get them from this layer; behavior follows isl error handling.
- Callback adapters transfer ownership through `manage(arg)` for callback inputs supplied by isl. If an isl callback contract provides borrowed rather than owned pointers for a specific function, this generated pattern would be unsafe. In this chunk, list SCC comparators use `manage_copy()` where two borrowed comparison arguments are visible.
- Callback functions do not catch C++ exceptions. Throwing through an isl C callback boundary would be undefined or at least ABI-risky.
- `to_C_str()` constructs `std::string tmp(res)` before checking `res`; a null return from `isl_ast_node_to_C_str` would dereference null.
- Stream operators set `badbit` when `isl_*_to_str` returns null, but most other wrappers simply return managed null/error objects and rely on checked result propagation.
- String/id convenience overloads derive ids from `ctx()`. Calling them on null wrappers may call `ctx()` with null `ptr`, depending on the underlying isl API behavior.
- Many `const &` overloads widen to temporary general wrappers, e.g. `basic_map` to `map` or `pw_aff` to `union_pw_aff`. This is convenient but can obscure allocation, copying, and possible semantic widening from basic/single-space forms to union forms.
- Generated repetition means defects in ownership or overload generation would affect many wrappers uniformly.

## Unresolved Cross-Chunk References

- The chunk begins after earlier `ast_expr` and first `ast_expr_op` context, so declarations and preceding implementations for AST expression wrappers are in prior chunks.
- `ast_expr_op` and `ast_node` subtype declarations, `type` constants, constructors from base wrappers, and conversion operators are declared earlier in the header.
- `set`, `union_set`, `union_map`, `union_pw_aff`, `union_pw_multi_aff`, `aff`, `val`, `space`, and many list wrappers are referenced here but implemented outside this line range.
- `ctx::free_user` and id construction with C++ user pointers are referenced by `id::try_user()`/`id::user()` but defined elsewhere.
- `schedule_node::prefix_schedule_union_map()` starts at the final line of this chunk and continues in the next chunk, along with the rest of `schedule_node` and its subtype/list wrappers.
