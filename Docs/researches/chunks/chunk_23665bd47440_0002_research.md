# Chunk Research: chunk_23665bd47440_0002

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/isl-noexceptions.h`
Line range: 6892-18225

## Scope

This chunk is a large generated implementation slice of isl's C++ no-exceptions wrapper header. It starts inside the tail of `operator<<` for `isl::ast_expr_op_le`, then covers complete implementations for many AST, set/map, affine, point, and schedule wrapper classes, and ends just after the beginning of `isl::schedule_node_filter`.

The code is almost entirely thin RAII forwarding around the C isl API. The repeated wrapper pattern is:

- `manage(__isl_take T *ptr)` and `manage_copy(__isl_keep T *ptr)` factory helpers.
- Default constructor initializes `ptr` to `nullptr`.
- Copy constructor calls `copy()`.
- `__isl_take` constructor adopts raw C ownership.
- Assignment uses copy-and-swap on `ptr`.
- Destructor frees the raw isl object when non-null.
- `copy()`, `get()`, `release()`, `is_null()`, and `ctx()` expose C ownership and context operations.
- Member functions call a corresponding `isl_*` C API and wrap the result with `manage`.
- `operator<<` functions call `isl_*_to_str`, stream the returned C string, and `free` it.

## APIs And Data Defined

AST expression operator subclasses in this chunk include `ast_expr_op_lt`, `ast_expr_op_max`, `ast_expr_op_member`, `ast_expr_op_min`, `ast_expr_op_minus`, `ast_expr_op_mul`, `ast_expr_op_or`, `ast_expr_op_or_else`, `ast_expr_op_pdiv_q`, `ast_expr_op_pdiv_r`, `ast_expr_op_select`, `ast_expr_op_sub`, and `ast_expr_op_zdiv_r`. Each is a subtype wrapper over `isl_ast_expr *` with constructors, assignment, `ctx()`, and stream output. The chunk starts with only the final stream-output body for `ast_expr_op_le`.

AST node wrappers include `ast_node`, subtype wrappers `ast_node_block`, `ast_node_for`, `ast_node_if`, `ast_node_mark`, `ast_node_user`, and `ast_node_list`. `ast_node` exposes annotation lookup, C-code string conversion, list conversion, and templated `isa`/`as` subtype checks. Subtypes expose block children, loop body/condition/increment/init/iterator/degenerate state, if condition/then/else/has-else state, mark id/node, and user expression. `ast_node_list` provides list allocation, singleton construction, add/at/clear/concat/drop/foreach/insert/size.

Set/map wrappers are a major part of the chunk:

- `basic_map` and `map` cover affine hull, parameter alignment, apply/domain/range composition, bind, coalesce, complement, curry/uncurry, deltas, equality detection, dimension queries, domain/range extraction, products, lexicographic min/max, gist/intersection/subtraction/union, tuple ids/names, projection, preimage, wrapping/zipping, sample/universe/equal constructors, and conversions to list/union/pw-multi-aff forms.
- `basic_set` and `point` cover similar set-domain APIs, including apply, hulls, bounds, divs, dimensions, identity/translation, intersection/gist, emptiness/equality/subset/boundedness tests, sample point, tuple metadata, wrapping, param operations, and conversion to set/list/union-set.
- `basic_map_list`, `map_list`, and `basic_set_list` implement the generated list wrapper API: allocation, singleton construction, add/at/clear/concat/drop/foreach/insert/size/streaming.

Small foundational wrappers include `constraint`, `fixed_box`, `id`, `id_list`, `id_to_ast_expr`, and `local_space`. `constraint` can allocate equalities/inequalities and set coefficients/constants. `fixed_box` exposes offset/size and related ownership helpers. `id` wraps allocation from string, copy/free, equality, user pointer, name, context, and streaming. `id_list` has the standard generated list API plus string overloads. `id_to_ast_expr` allocates and sets id-to-expression mappings. `local_space` wraps construction from `space` and basic ownership/context helpers.

Affine and piecewise affine wrappers include `multi_aff`, `multi_id`, `multi_pw_aff`, `multi_union_pw_aff`, `multi_val`, `pw_aff`, `pw_aff_list`, `pw_multi_aff`, and `pw_multi_aff_list`. These expose conversions among affine, multi-affine, piecewise, union, map, set, and list representations; arithmetic operations such as add/sub/union_add/product/min/max/neg/scale/scale_down/mod/div; domain/range products and pullbacks; domain/gist/intersect/subtract operations; tuple and range id operations; zero/identity/static constructors; and list access. Many overloads delegate through wider wrapper types such as `pw_multi_aff`, `multi_pw_aff`, `union_pw_aff`, `multi_union_pw_aff`, or `union_pw_multi_aff`.

Schedule wrappers include `schedule`, `schedule_constraints`, `schedule_node`, `schedule_node_band`, `schedule_node_context`, `schedule_node_domain`, `schedule_node_expansion`, and `schedule_node_extension`, with the first few constructor lines of `schedule_node_filter`. They cover schedule construction from domain, parameter alignment, domain/map/root access, partial schedule insertion, pullback, sequencing, schedule-constraint getters/setters and schedule computation, schedule-node traversal/navigation/grafting/insertion/order/prefix schedule queries, and band-specific transforms such as mod/scale/scale_down/shift/split/tile/coincidence/permutability/AST loop type options.

## Control Flow

There is no complex algorithm implemented directly in this chunk. Runtime behavior is mostly single-step forwarding:

1. Copy or adopt the current raw isl pointer depending on whether the C API consumes ownership.
2. Convert enum wrapper values with `static_cast<enum isl_dim_type>` where needed.
3. Release owned argument wrappers for `__isl_take` C parameters.
4. Call the `isl_*` C API.
5. Wrap the raw result with the matching C++ wrapper via `manage`.

Const wrapper methods that call consuming C APIs usually pass `copy()` so the C++ object remains logically immutable. Overloads for narrower types frequently construct a wider wrapper and delegate, for example `basic_map` to `map`, `basic_set` or `point` to `set`, `multi_aff` or `pw_aff` to `pw_multi_aff`, and `map` to `union_map` for union-level operations.

Callback-based control flow appears in generated `foreach` and traversal methods. List wrappers and `map::foreach_basic_map`, `pw_aff::foreach_piece`, and schedule-node traversal methods allocate a stack `fn_data`/`test_data` struct containing a `std::function`, pass a non-capturing C lambda to isl, wrap each C callback argument with `manage` or `manage_copy`, call the C++ callback, and return `stat`, `boolean`, or raw node results back to C via `release()`.

Subtype checks use templated `isa_type`, `isa`, and `as`. `as<T>()` checks the C node kind and calls `isl_die(..., isl_error_invalid, "not an object of the requested subtype", return T())` on mismatch rather than throwing a C++ exception.

Stream operators have a small error path: if `isl_*_to_str` returns null, they set `std::ios_base::badbit` and return without writing.

## State And Data Effects

The primary state is the owned raw isl pointer stored in each wrapper's `ptr` member. Constructors, assignment, `release()`, and destructors change only wrapper ownership state:

- Copy constructors and `copy()` increment or duplicate isl-side ownership through `isl_*_copy`.
- `release()` transfers ownership out and sets the wrapper `ptr` to `nullptr`.
- Destructors call the matching `isl_*_free` only when `ptr` is non-null.
- Assignment swaps pointers with a by-value temporary, allowing old state to be freed when the temporary destructs.

Most transformation/query methods do not mutate the C++ wrapper object, but they can allocate new isl objects, update isl refcounts, and record errors in the underlying isl context. Methods returning transformed objects often consume temporary argument wrappers through `release()`.

The no-exceptions wrapper surface uses `boolean`, `stat`, `size`, and wrapper objects to carry isl return states. Null raw results generally become null wrapper objects; there are few explicit null checks outside `is_null()`, subtype checks, and stream conversion.

Callbacks can transfer ownership of callback arguments differently depending on the C API contract. List `foreach` callbacks often wrap the callback argument with `manage(arg_0)`, while schedule traversal read-only callbacks use `manage_copy(arg_0)`. Bottom-up schedule mapping consumes the callback node with `manage(arg_0)` and expects the C++ callback to return a replacement node whose raw pointer is released back to isl.

## Dependencies

This chunk depends on the declarations and type aliases earlier in `isl-noexceptions.h`, including wrapper class declarations, `isl::boolean`, `isl::stat`, `isl::size`, `isl::dim`, subtype `type` constants, and overload declarations for types implemented outside the line range.

It depends heavily on the C isl headers and ABI for raw types and functions, including:

- AST APIs: `isl_ast_expr_*`, `isl_ast_node_*`, and `isl_ast_node_list_*`.
- Set/map APIs: `isl_basic_map_*`, `isl_map_*`, `isl_basic_set_*`, `isl_point_*`, and their list APIs.
- Constraint/id/local-space APIs: `isl_constraint_*`, `isl_fixed_box_*`, `isl_id_*`, `isl_id_list_*`, `isl_id_to_ast_expr_*`, `isl_local_space_*`.
- Affine APIs: `isl_multi_aff_*`, `isl_multi_id_*`, `isl_multi_pw_aff_*`, `isl_multi_union_pw_aff_*`, `isl_multi_val_*`, `isl_pw_aff_*`, `isl_pw_multi_aff_*`, and list APIs.
- Schedule APIs: `isl_schedule_*`, `isl_schedule_constraints_*`, `isl_schedule_node_*`, and schedule-node subtype APIs.

The implementation also relies on standard C/C++ facilities: `std::swap`, `std::function`, `std::string`, `std::ostream`, `std::ios_base::badbit`, and C `free`.

Cross-type dependencies are significant. Many methods in this chunk call constructors or methods on wrapper classes not fully present in the chunk, such as `set`, `space`, `val`, `aff`, `union_set`, `union_map`, `union_pw_aff`, `union_pw_multi_aff`, `union_pw_aff_list`, `set_list`, `val_list`, and `union_set_list`. Correct behavior requires those wrapper families' ownership semantics to match the patterns used here.

## Risks And Invariants

- Ownership annotations are the key invariant. Any mismatch between `copy()`, `get()`, `release()`, `manage`, and `manage_copy` can produce leaks, double frees, or use-after-free around raw isl pointers.
- `ctx()` and most C API calls dereference `ptr` without an `is_null()` guard. Calling them on default-constructed or released wrappers is unsafe unless the underlying isl API tolerates null for that specific function.
- Callback wrappers are sensitive to the C callback ownership contract. Replacing `manage` with `manage_copy`, or the reverse, in a generated callback can silently change ownership and lifetime.
- Callback exceptions are not caught. Since this is a no-exceptions wrapper over C callbacks, a thrown C++ exception crossing the C isl callback boundary would be undefined or at least outside the design contract.
- `as<T>()` uses `isl_die` and a default return value on subtype mismatch. Callers must not assume C++ exceptions or RTTI-style failure behavior.
- Many overloads delegate through wider wrapper types. A bug in `map`, `set`, `pw_multi_aff`, `union_map`, or union piecewise wrappers can affect apparently unrelated narrower wrappers such as `basic_map`, `basic_set`, `point`, `multi_aff`, and `pw_aff`.
- Stream operators allocate C strings and free them manually. The invariant is that every non-null `isl_*_to_str` result is released with `free`, not an isl-specific free or `delete`.
- String overloads construct temporary `isl::id` or `isl::val` using `ctx()`. They inherit the null-pointer risk of `ctx()` and require the current object's context to be valid.
- Generated repetition creates a high risk for mechanical inconsistencies: wrong C function prefix, wrong wrapper return type, wrong enum conversion, or forgetting `.as<schedule_node_band>()` after band-transform APIs would still be syntactically plausible.
- Schedule-node subtype methods returning `schedule_node_band` call `manage(res).as<schedule_node_band>()`, so they depend on the returned raw node actually having the expected subtype after isl transformation.

## Unresolved Cross-Chunk References

- Lines 6892-6902 are only the end of `operator<<` for `ast_expr_op_le`; the class implementation starts before this chunk.
- `schedule_node_filter` begins at line 18221 but is not implemented in this chunk beyond its first constructors. Its accessors and remaining behavior are in the next chunk.
- Declarations for all wrapper classes and many inline overload targets are outside this range, so this chunk cannot by itself verify API completeness or overload consistency.
- Several delegated wrapper families are referenced but not implemented in this range, including `set`, `space`, `val`, `aff`, `union_set`, `union_map`, `union_pw_aff`, `union_pw_multi_aff`, `union_pw_aff_list`, `set_list`, `val_list`, and `union_set_list`.
- The generated source or script that produced `isl-noexceptions.h` is not visible in this chunk, so generator-level invariants and why particular overloads delegate through specific wider wrapper types remain external.
- Error semantics are partly determined by earlier definitions of `boolean`, `stat`, `size`, `isl_die`, and isl context error handling outside this chunk.
