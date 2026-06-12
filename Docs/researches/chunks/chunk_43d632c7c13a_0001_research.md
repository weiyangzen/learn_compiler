# Chunk Research: chunk_43d632c7c13a_0001

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp.h`
Line range: 1-6761

## Scope

This chunk is the opening portion of isl's generated C++ binding header. It establishes the include guard, exception and context helpers, includes the underlying C isl headers, forward-declares all C++ wrapper types, declares a large set of RAII wrapper classes, and begins the inline implementations for `isl::aff`, `isl::aff_list`, `isl::ast_build`, `isl::ast_expr`, `isl::ast_expr_id`, and `isl::ast_expr_int`. The chunk ends at the first line of `ast_expr_op` implementation, so most method bodies for the declared classes are in later chunks.

## APIs and Types

The file begins with `ISL_CPP` include guards and includes C++ standard headers for callbacks, ownership, streaming, exceptions, strings, and type traits. Under C++17 it also includes `<any>` and `<optional>` for `isl::id` user payload helpers.

The initial `isl::ctx` wrapper is a very small owner-like adapter around `isl_ctx *`. It supports construction from a raw `isl_ctx *`, `get()`, `release()`, and, under C++17, a `free_user(void *)` deleter for dynamically allocated `std::any` values attached to isl ids.

Exception support is controlled by `ISL_USE_EXCEPTIONS`. With exceptions enabled, `isl::exception` derives from `std::exception`, stores its message in `std::shared_ptr<std::string>`, exposes `throw_error`, `throw_invalid`, and `throw_last_error`, and maps isl error codes to typed subclasses such as `exception_abort`, `exception_alloc`, `exception_internal`, `exception_invalid`, `exception_quota`, and `exception_unsupported`. With exceptions disabled, `isl::exception` is a small aborting shim that prints invalid-argument diagnostics and calls `abort()`. `ISL_CPP_TRY` and `ISL_CPP_CATCH_ALL` abstract try/catch blocks so callback wrappers compile both ways.

`options_scoped_set_on_error` temporarily sets the isl context `on_error` option and restores it in its destructor. Most generated method bodies use this to force isl errors into either recoverable errors for C++ exceptions or aborts when exceptions are disabled.

After the helper block, the header includes many C isl APIs: `id`, `id_to_id`, `space`, `val`, `aff`, `set`, `map`, `ilp`, union set/map, flow, schedule, schedule node, AST build, and fixed box headers. It then forward-declares wrapper classes for affine expressions, lists, AST expression and AST node subtypes, sets/maps, schedules, union types, spaces, ids, points, and values.

Declared wrapper classes in this range include:

- Affine and piecewise affine families: `aff`, `multi_aff`, `pw_aff`, `multi_pw_aff`, `pw_multi_aff`, `union_pw_aff`, `multi_union_pw_aff`, `union_pw_multi_aff`, plus their list forms where applicable.
- Set/map families: `basic_set`, `set`, `union_set`, `basic_map`, `map`, `union_map`, plus list forms.
- AST families: `ast_build`, `ast_expr`, `ast_expr_id`, `ast_expr_int`, `ast_expr_op` and concrete op subclasses, `ast_node` and concrete node subclasses, plus node lists.
- Schedule families: `schedule`, `schedule_constraints`, `schedule_node` and concrete node subclasses for band, context, domain, expansion, extension, filter, guard, leaf, mark, sequence, and set.
- Utility wrappers: `id`, `id_list`, `id_to_ast_expr`, `id_to_id`, `space`, `val`, `val_list`, `multi_val`, `fixed_box`, `point`, `union_access_info`, and `union_flow`.

For every C object wrapper, the generated API follows a common shape: protected raw `isl_* *ptr`, a protected `__isl_take` constructor, friend `manage` and `manage_copy` functions, default and copy constructors, assignment by copy-swap, destructor, `copy()`, `get()`, `release()`, `is_null()`, and `ctx()`. Most domain operations are thin inline declarations that return other wrapper objects and mirror the names of underlying C functions or generated convenience overloads.

Several type hierarchies expose runtime subtype checks through `template <class T> bool isa() const` and `template <class T> T as() const`. `ast_expr` dispatches on `isl_ast_expr_get_type`, `ast_expr_op` dispatches on `isl_ast_expr_op_get_type`, `ast_node` dispatches on `isl_ast_node_get_type`, and `schedule_node` similarly supports concrete schedule-node downcasts.

`isl::id` gains C++17-only APIs for attaching and retrieving typed `std::any` user data: an extra constructor with `(ctx, string, any)`, `try_user<T>()`, and `user<T>()`. Implementations for these methods are outside this chunk.

The implemented portion begins at line 4578. It defines `manage/manage_copy`, core RAII methods, printing, and many operations for `aff`; list operations and callback adapters for `aff_list`; persistent callback handling and AST generation entry points for `ast_build`; core RAII, subtype dispatch, C-code conversion, and printing for `ast_expr`; and accessors for `ast_expr_id` and `ast_expr_int`.

## Control Flow

The dominant control-flow pattern is generated wrapper forwarding:

1. Check `ptr` and consuming arguments for null.
2. Capture the current isl context with `ctx()` or a direct `isl_*_get_ctx`.
3. Construct `options_scoped_set_on_error` to configure isl error behavior for the call.
4. Call an underlying `isl_*` C function with either `copy()`, `get()`, or `release()` depending on ownership requirements.
5. If the C result is null or a negative status, call `exception::throw_last_error(saved_ctx)`.
6. Wrap successful returned pointers with `manage(res)`.

Many overloads do not call C directly. Instead, they convert a narrow object into a richer wrapper and delegate, for example `aff` operations often construct `isl::pw_aff(*this)` or `isl::multi_aff(*this)` and call the corresponding piecewise or multi operation. String overloads commonly allocate an `isl::id(ctx(), id)` or `isl::val(ctx(), value)` and delegate to the typed overload.

Copy construction for most wrappers is not nullable: copying a wrapper with a null `ptr` throws invalid input. Default construction creates a null wrapper, but almost every operation except `is_null()` and assignment rejects it.

`aff_list::foreach` and `aff_list::foreach_scc` adapt C++ callbacks to C callbacks. They store `std::function` and `std::exception_ptr` in stack data structs, call user functions through lambdas passed to isl, convert exceptions into `isl_stat_error` or `isl_bool_error`, and rethrow captured exceptions after the C call returns.

`ast_build` has more involved callback control flow. `set_at_each_domain()` copies the build object, stores the supplied callback in shared state, and registers a static C callback with `isl_ast_build_set_at_each_domain`. AST construction methods such as `access_from`, `call_from`, `expr_from`, `node_from`, and `schedule()` check the callback state after the isl call and rethrow any captured exception. `release()` is forbidden when persistent callbacks are installed because isl may retain the callback data pointer.

Streaming operators call isl `*_to_str`, write the returned C string to an `std::ostream`, then free it. `ast_expr::to_C_str()` similarly calls `isl_ast_expr_to_C_str`, constructs a `std::string`, and frees the C buffer, though it does not explicitly null-check the returned pointer in this chunk.

## State and Ownership

Each wrapper's primary state is its raw isl pointer. Ownership transfer is explicit:

- `copy()` returns a new owned C pointer without changing the wrapper.
- `get()` returns a borrowed C pointer.
- `release()` transfers the owned pointer out and nulls the wrapper.
- Destructors free non-null owned pointers with the matching `isl_*_free`.
- Methods taking wrapper arguments by value often consume them with `release()`.
- Methods taking `const &` generally call another wrapper method or use borrowed/copy semantics.

The error path depends on state stored in the isl context. Before most calls, the generated code changes `on_error`; after a failed call, `throw_last_error` reads `isl_ctx_last_error`, message, source file, and line, resets the isl context error, and throws a typed C++ exception when enabled.

Callback state is local for `aff_list` traversal, but persistent for `ast_build::set_at_each_domain` through `std::shared_ptr<at_each_domain_data>`. Copying an `ast_build` copies that shared callback state, so exceptions and callback lifetime can cross wrapper copies.

Under C++17, id user payload state is stored outside the wrapper in isl's user pointer slot as a heap-allocated `std::any`, with `ctx::free_user` intended as the cleanup hook.

## Dependencies

This chunk depends directly on the C isl API and its ownership annotations/macros, including `__isl_take`, `__isl_keep`, `__isl_give`, `isl_stat`, `isl_bool`, `isl_error`, `ISL_ON_ERROR_CONTINUE`, and `ISL_ON_ERROR_ABORT`. It requires a wide set of isl C headers so the generated wrapper declarations can name all pointer types and functions.

The C++ standard-library dependencies are `std::function`, `std::shared_ptr`, `std::exception`, `std::exception_ptr`, `std::current_exception`, `std::rethrow_exception`, `std::string`, `std::to_string`, `std::enable_if`, `std::is_same`, `std::ostream`, and, conditionally, `std::any` and `std::optional`.

The generated code also depends on C allocation routines for returned strings (`free`) and, in no-exception builds, `fprintf` and `abort`.

## Risks and Edge Cases

Null wrappers are easy to create through default construction, but nearly all meaningful operations reject them at runtime. This is intentional but means misuse is detected dynamically rather than by the type system.

Many overloads consume by-value arguments with `release()`. Callers must understand that passing an object by value creates a wrapper copy first, while passing a temporary transfers the temporary's pointer. Incorrect assumptions about copied versus consumed state can be subtle when reading generated code.

The header is very large and generated. Any manual edit risks breaking consistency between declarations and definitions, overload sets, ownership annotations, or C API naming conventions.

`options_scoped_set_on_error` mutates context-wide error handling. The RAII restore pattern is sound for simple call stacks, but it still means wrapper calls temporarily alter shared `isl_ctx` state and may be sensitive to concurrent use of the same context.

Callback adapters have exception bridging, but only where the generator added `exception_ptr` plumbing. Direct C calls returning strings or borrowed data need individual null/error checks; `ast_expr::to_C_str()` constructs `std::string` from the returned pointer before checking for null, so a null return would be unsafe in this chunk.

`ast_build` copies share callback data. This preserves callback lifetime for isl, but shared exception state can be surprising if several copied build objects are used around the same callback.

When exceptions are disabled, invalid input and unexpected error paths abort the process. Consumers compiling with `ISL_USE_EXCEPTIONS=0` get no recoverable error path from these bindings.

## Unresolved Cross-Chunk References

Most class declarations in this chunk have implementations after line 6761. This includes `ast_expr_op` methods and all concrete AST op subtype implementations, `ast_node` and AST node subtype implementations, set/map/schedule/union/value/space/id implementations, arithmetic operators or additional streaming helpers for later types, and the C++17 `id` user-data helpers.

Several declarations delegate to wrapper constructors and methods whose definitions are outside this chunk, such as conversions among `aff`, `multi_aff`, `pw_aff`, `pw_multi_aff`, `union_pw_aff`, and `union_pw_multi_aff`. The behavior described here is visible from declarations and early implementations, but full conversion details require later chunks.

The chunk starts at the file beginning, so there are no prior source chunks required to understand setup. It ends mid-implementation at `ast_expr_op::ast_expr_op(__isl_take isl_ast_expr *ptr)`, so the next chunk is needed to complete AST expression operator control flow and verify consistency of subtype casts and streaming operators.
