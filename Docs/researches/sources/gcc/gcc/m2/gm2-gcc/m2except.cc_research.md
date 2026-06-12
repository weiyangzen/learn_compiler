# Research: sources/gcc/gcc/m2/gm2-gcc/m2except.cc

## Purpose
`m2except.cc` builds GCC exception-handling trees for gm2 by modeling its output after the C++ front end. It declares the needed `__cxa_*` runtime entry points, constructs `THROW_EXPR` and `TRY_BLOCK`/`HANDLER` nodes, and wires catch begin/end cleanup behavior.

## Important APIs/data structures
- Public API:
  - `m2except_InitExceptions`
  - `m2except_BuildThrow`
  - `m2except_BuildTryBegin`
  - `m2except_BuildTryEnd`
  - `m2except_BuildCatchBegin`
  - `m2except_BuildCatchEnd`
- Runtime function trees cached as GTY globals:
  - `fn_begin_catch_tree`
  - `fn_end_catch_tree`
  - `fn_throw_tree`
  - `fn_rethrow_tree`
  - `fn_allocate_exception_tree`
  - `fn_free_exception_tree`
  - `cleanup_type`
  - `gm2_eh_int_type`
- Internal helpers mimic the C++ front end:
  - `do_call0/1/3`
  - `build_target_expr_with_type`, `get_target_expr`
  - `begin_try_block`, `begin_handler`, `finish_handler`, `finish_expr_stmt`

## Control flow
- `m2except_InitExceptions` must run first. It enables exceptions, initializes EH state, declares all required runtime entry points using `m2decl`, creates the EH type-info pointer for integer exceptions, and marks GCC statement codes as typed.
- `gm2_build_throw` has two paths:
  1. `exp == NULL_TREE` builds a rethrow via `__cxa_rethrow`.
  2. Otherwise it allocates exception storage with `__cxa_allocate_exception`, attaches `__cxa_free_exception` as EH-only cleanup on the allocation `TARGET_EXPR`, stores the exception payload into the allocated object, then emits a `THROW_EXPR` that calls `__cxa_throw`.
- Try/catch building is statement-list driven:
  1. `m2except_BuildTryBegin` creates a `TRY_BLOCK` and pushes its statement list.
  2. `m2except_BuildTryEnd` seals try statements and switches the active statement list to handlers.
  3. `m2except_BuildCatchBegin` creates a `HANDLER`, emits `__cxa_begin_catch`, and returns the handler.
  4. `m2except_BuildCatchEnd` wraps the handler body in `TRY_FINALLY_EXPR` with `__cxa_end_catch` cleanup and then seals the handler sequence.

## Dependencies
- GCC EH machinery from `gcc-consolidation.h`, builtin EH pointer access, and exception tree codes.
- gm2 subsystems:
  - `m2decl` for runtime function declarations.
  - `m2block` for statement-list management.
  - `m2expr` and `m2type` for payload conversion and object typing.
  - `m2statement`, `m2tree`, `m2treelib`, and `m2assert`.
- Generated GC support via `gt-m2-m2except.h`.

## Integration points
- Called by front-end code that lowers Modula-2 exception constructs into GCC trees.
- Relies on GCC/C++ runtime ABI names such as `__cxa_throw`, `__cxa_begin_catch`, and `_ZTIi`, so it is tightly coupled to the C++ exception runtime.
- Uses `m2block`’s active statement-list stack, so it integrates with the same block/statement infrastructure as normal gm2 code generation.

## Risks
- `gm2_build_throw` currently converts the input expression to integer type and then unconditionally replaces it with `m2expr_GetIntegerOne(location)`, so payload content is effectively discarded in the visible implementation. If intentional, the file only supports integer marker exceptions; if accidental, it is a serious semantic limitation.
- The type-info lookup is hard-coded to `_ZTIi`, meaning EH matching is pinned to C++ `int` rather than a richer Modula-2-specific type taxonomy.
- Correctness depends on `m2except_InitExceptions` being called before any builder use; the public API does not enforce that.

## Test/build signals
- No local tests are present.
- Strong build-time signals include GTY globals, `init_eh()`, typed statement-code registration, and direct dependence on GCC EH tree nodes.
- High-value regression coverage would exercise throw/rethrow, nested try/catch statement-list restoration, and runtime linkage against the expected `__cxa_*` entry points.
