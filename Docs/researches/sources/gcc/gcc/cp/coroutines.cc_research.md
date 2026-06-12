# Research: sources/gcc/gcc/cp/coroutines.cc

## Purpose

`sources/gcc/gcc/cp/coroutines.cc` implements GCC's C++ front-end coroutine lowering. It validates coroutine language rules, resolves promise/handle APIs, builds semantic representations for `co_await`, `co_yield`, and `co_return`, and finally rewrites a user function into:

- a ramp function that allocates and initializes the coroutine frame,
- an actor/resumer function that executes the coroutine state machine,
- a destroy shim that enters the actor in destruction mode.

The file is both a semantic checker and a tree-to-tree lowering pass. Its logic is intentionally front-end specific: it operates on GCC `tree` nodes, synthesizes artificial declarations, and emits internal builtins such as `IFN_CO_FRAME` and `IFN_CO_ACTOR`.

## Important APIs/Data Structures

### Coroutine-global metadata

The file maintains a translation-unit coroutine registry:

- `coroutine_info` stores per-function cached promise/traits/handle information, synthesized actor/destroy decls, proxies for self-handle and promise objects, and one-shot diagnostic flags.
- `coroutine_info_table` is a GC-managed hash table keyed by original `FUNCTION_DECL`.
- `to_ramp` maps synthesized actor/destroy decls back to the original ramp decl, mainly for module streaming and lookup.

Key accessors:

- `get_or_insert_coroutine_info`
- `get_coroutine_info`
- `coro_get_ramp_function`
- `coro_get_actor_function`
- `coro_get_destroy_function`
- `coro_set_transform_functions`

### Coroutine library/protocol resolution

The semantic front of the file resolves required standard/library interfaces:

- `ensure_coro_initialized()` lazily creates identifiers and fetches `std::coroutine_traits` and `std::coroutine_handle`.
- `instantiate_coro_traits()` builds `coroutine_traits<R, Args...>`.
- `find_promise_type()` extracts `promise_type`.
- `instantiate_coro_handle_for_promise_type()` builds `coroutine_handle<promise_type>`.
- `get_handle_type_address()` and `get_handle_type_from_address()` validate handle helper APIs.
- `lookup_promise_method()` and `coro_build_promise_expression()` look up and build promise method invocations.

These functions define the semantic contract between the front end and the user-provided promise/awaitable types.

### Keyword lowering entry points

Primary semantic entry points exposed to the parser/semantic layer:

- `finish_co_await_expr()`
- `finish_co_yield_expr()`
- `finish_co_return_stmt()`
- `coro_validate_builtin_call()`

`build_co_await()` is the core helper: it applies `operator co_await` / `await_transform`, validates `await_ready`, `await_suspend`, `await_resume`, decides whether the awaiter already has stable storage, and records a `CO_AWAIT_EXPR` with enough attached information for later expansion.

### Transform helpers

The file uses a large set of tree walkers and synthetic builders:

- Artificial declaration builders: `coro_build_artificial_var`, `coro_build_artificial_var_with_dve`, `create_named_label_with_ctx`.
- Frame access helpers: `coro_build_frame_access_expr`, `coro_make_frame_entry`.
- Rewrite walkers: `rewrite_param_uses`, `transform_local_var_uses`, `transform_await_wrapper`, `await_statement_walker`, `await_statement_expander`.
- Statement/temporary normalization: `maybe_promote_temps`, `flatten_await_stmt`, `process_conditional`, `expand_one_truth_if`, `replace_continue`.

These functions convert source-like trees into a form that can safely suspend in the middle of expressions and structured control flow.

### Code generation helpers

Major synthesis functions:

- `build_actor_fn()` emits the resumable state-machine body.
- `build_destroy_fn()` emits the destruction entry point.
- `build_coroutine_frame_alloc_expr()` and `build_coroutine_frame_delete_expr()` resolve allocator/deallocator behavior.
- `build_ramp_function()` emits the replacement user-visible function that allocates the frame, constructs parameter copies and promise, obtains the return object, and starts the actor.
- `build_init_or_final_await()` synthesizes `initial_suspend` and `final_suspend`.

### `cp_coroutine_transform`

The class defined in `coroutines.h` is implemented here. Its lifecycle methods are the top-level pass boundary:

- constructor: validates the function and seeds core frame/helper types,
- `apply_transforms()`: analyzes and rewrites the original body, computes frame layout, and builds the ramp,
- `finish_transforms()`: emits the actor and destroy functions once analysis is complete.

## Control Flow

### 1. Early semantic classification

When the parser encounters `co_await`, `co_yield`, or `co_return`, the corresponding `finish_*` function:

- rejects disallowed contexts such as `main`, constructors/destructors, `constexpr`, deduced return type, varargs, and unevaluated operands,
- marks `DECL_COROUTINE_P`,
- initializes coroutine support state,
- resolves traits/promise/handle information,
- builds semantic trees that defer final expansion until lowering.

`co_yield` is normalized to `co_await p.yield_value(expr)`. `co_return` is normalized to a `CO_RETURN_EXPR` carrying the eventual promise method call.

### 2. Coroutine transform setup

`cp_coroutine_transform::apply_transforms()` starts after template-dependent information is resolved:

- splits out the original body from the user function, which becomes the ramp shell,
- records original block trees,
- analyzes parameters with `analyze_fn_parms()`,
- creates empty actor and destroy helper declarations,
- synthesizes initial and final suspend await expressions,
- wraps the original body with coroutine scaffolding using `wrap_original_function_body()`.

The wrapping stage is important: it inserts artificial locals like `_Coro_resume_fn`, `_Coro_destroy_fn`, `_Coro_promise`, `_Coro_resume_index`, frame refcount fields, exception handling, and the final-suspend label.

### 3. Await and local-state analysis

Still inside `apply_transforms()`:

- `await_statement_walker()` scans each statement, normalizing control flow that cannot directly contain suspend points.
- `co_return` is rewritten to promise calls plus `goto final_suspend`.
- `if`, `switch`, `for`, `while`, and `do` are reshaped so that awaits live in statement contexts with explicit temporaries/labels.
- `maybe_promote_temps()` promotes temporaries that must survive suspension into bind-scope variables, and later into frame slots.
- `register_local_var_uses()` walks bind scopes and assigns frame fields to locals that may need storage across suspension.

This stage effectively turns arbitrary source expressions into a suspend-safe, flattenable form before actual await expansion.

### 4. Frame layout and ramp generation

Once await/local analysis is complete:

- the coroutine frame record is assembled and finished with all discovered fields,
- `build_ramp_function()` validates allocator/deallocator and `get_return_object`,
- the ramp allocates frame storage via `IFN_CO_FRAME`-adjusted size,
- stores actor/destroy function pointers into the frame,
- copies parameters into frame fields,
- constructs the promise object, installs cleanup actions, computes the return object, initializes `_Coro_resume_index`, and invokes the actor once,
- returns the promise-supplied return object or the allocation-failure alternative.

The ramp also manages a frame reference count so ownership can be coordinated between the caller/ramp and the coroutine body across suspension and exceptional completion.

### 5. Actor and destroy emission

`cp_coroutine_transform::finish_transforms()` emits executable helper functions:

- `build_actor_fn()` creates a dispatcher keyed by `_Coro_resume_index`.
- Even indices represent resume points; odd indices represent destroy points.
- The actor transforms all remaining `CO_AWAIT_EXPR` nodes into explicit control flow using labels, resume-index stores, and calls to awaiter methods.
- It decrements frame refcount on completion, runs promise and parameter copy destruction when ownership reaches zero, and frees the frame if needed.
- `build_destroy_fn()` sets the low bit in `_Coro_resume_index` and tail-calls the actor, reusing the actor's destroy dispatch.

The actor also handles continuation chaining by tail-calling `BUILT_IN_CORO_RESUME` on a continuation handle when `await_suspend()` returns a handle.

## Dependencies

This file depends heavily on GCC C++ front-end internals:

- Tree and declaration machinery from `cp-tree.h`, `tree.h`, `stmt.h`, `tree-iterator.h`.
- Type/layout helpers from `stor-layout.h`.
- Diagnostics via `gcc-rich-location.h`.
- GC-aware containers from `hash-map.h`.
- Pretty-print and dump support from `langhooks.h` and `cxx-pretty-print.h`.
- Declarations from `coroutines.h`.

It also assumes availability of GCC internal builtins/internal functions such as:

- `BUILT_IN_CORO_RESUME`
- `IFN_CO_FRAME`
- `IFN_CO_ACTOR`

Semantically, it depends on the standard coroutine protocol being expressible in terms of promise methods and awaiter methods found by normal C++ lookup.

## Integration Points

- Parser/semantic actions call `finish_co_await_expr`, `finish_co_yield_expr`, and `finish_co_return_stmt` during initial AST construction.
- The broader C++ front end instantiates `cp_coroutine_transform` after template substitution and semantic completeness, then runs `apply_transforms()` / `finish_transforms()`.
- Module streaming uses `coro_set_ramp_function()` and `coro_set_transform_functions()` to preserve relationships among original/synthesized functions.
- Middle-end coroutine support consumes the synthetic actor/ramp trees and internal builtins emitted here.
- Debug dumping hooks (`coro_maybe_dump_*`) integrate with GCC dump infrastructure for coroutine-specific inspection.

## Risks

- The file encodes many phase-order assumptions. Running lowering before types/promise methods are complete will produce incorrect trees or diagnostics.
- Control-flow rewriting is complex and fragile, especially around short-circuit expressions, loops with awaited iteration expressions, handlers, and temporary lifetime extension.
- Lifetime/ownership bugs in the refcounted frame protocol could leak frames, double-destroy state, or destroy promise/parameter objects too early.
- Correctness depends on subtle distinctions between stable lvalues, temporaries, references, `this`, lambda closure objects, and compiler-generated temporaries.
- Exception paths are especially high risk: initial suspend failures, `unhandled_exception`, final suspend `noexcept` requirements, and cleanup ordering all interact.
- The actor's resume/destroy index encoding uses implicit conventions (even = resume, odd = destroy). Bugs here would manifest as control-flow corruption rather than simple type failures.

## Test/Build Signals

Strong signals for this file come from both build-time and behavioral tests:

- Front-end build/bootstrapping should catch missing declarations, invalid tree building, or verification failures.
- Coroutine-specific tests should cover promise lookup failures, allocator/deallocator selection, `await_suspend` return-type variants, `final_suspend` `noexcept` diagnostics, `co_yield`, `co_return`, and allocation-failure fallback.
- Regression tests should exercise loops, short-circuit boolean expressions, nested conditionals, temporaries with non-trivial destructors, lambdas, member coroutines using `this`, and exception paths through initial/final suspend.
- Dump-based debugging via `-fdump-lang-coro` is an important signal for validating frame layout and transformed actor/ramp structure when investigating failures.
