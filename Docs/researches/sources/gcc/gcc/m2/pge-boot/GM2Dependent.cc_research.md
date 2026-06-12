# Research: sources/gcc/gcc/m2/pge-boot/GM2Dependent.cc

## Purpose
This file implements the bootstrap runtime module dependency resolver for GNU Modula-2. It tracks registered modules, resolves initialization order from dependency callbacks, supports user-forced override orderings, and manages initial and termination procedure chains.

## Important APIs/data structures
- `M2Dependent_DependencyState` partitions modules into `unregistered`, `unordered`, `started`, `ordered`, and `user`.
- `M2Dependent__T2` is the core module node: name, library name, init/fini callbacks, dependency callback, and doubly linked list pointers.
- `Modules` is an array of circular lists keyed by dependency state.
- `M2Dependent_ProcedureList` and `M2Dependent_ProcedureChain` store initial and termination procedures.
- Debug/trace booleans such as `ModuleTrace`, `DependencyTrace`, and `ForceTrace` are configured from `GCC_M2LINK_RTFLAG`.

## Control flow
- `CheckInitialized` lazily initializes global state so the module can be used from generated constructors before `main`.
- `M2Dependent_RegisterModule` creates a module node and moves it onto the `unordered` list unless a duplicate is already present.
- `M2Dependent_ConstructModules` marks dynamic initialization active, flags the application module, dumps optional tracing, resolves import dependencies via `ResolveDependencies`, applies forced ordering overrides via `ForceDependencies`, moves the application module to the end, then calls each module's init callback in ordered-list order.
- During dependency resolution, `ResolveDependant` moves a module to `started`, invokes its dependency callback, and then marks it `ordered`. Dependency callbacks report edges back through `M2Dependent_RequestDependant` and `PerformRequestDependant`.
- `M2Dependent_DeconstructModules` runs termination procedures first, then walks the ordered module list in reverse and calls fini callbacks.
- Initial and termination procedures are appended to separate linked lists and executed in reverse registration order by `ExecuteReverse`.

## Dependencies
- C runtime headers and `unistd.h`
- `GStorage.h` for allocation
- `Glibc.h` for `printf`, `snprintf`, `write`, `getenv`, and string helpers
- `GASCII.h` and `GStrLib.h` for bootstrap-safe string handling
- `GSYSTEM.h` for runtime glue

## Integration points
- `GM2RTS` delegates its module lifecycle API directly to this implementation.
- Generated module constructors call `M2Dependent_RegisterModule` and provide a dependency callback.
- User-supplied forced order strings are consumed through `ConstructModules` via `overrideliborder`.
- Application startup and shutdown sequencing depends on this file calling initial procedures before the application module and termination procedures before reverse finalization.

## Risks
- The resolver relies on callbacks mutating global state during traversal; misuse can create hard-to-debug ordering issues.
- Cycles are detected only implicitly through the `started` list and tracing. The implementation avoids infinite recursion, but it does not surface a strong diagnostic or explicit cycle error.
- Duplicate registration only emits a warning when warning tracing is enabled; otherwise the duplicate is silently ignored.
- String handling uses raw `void *` and bootstrap-local `strcmp`/`strncmp` helpers, so malformed names or missing NUL terminators can destabilize lookup.
- The global lists and flags make the module non-thread-safe and non-reentrant.

## Test/build signals
- The file is generated from `M2Dependent.mod`, which is a signal that bootstrap behavior should be validated against the Modula-2 source, not patched here first.
- The presence of trace modes `pre`, `post`, `dep`, `force`, and `module` provides built-in runtime observability for order-resolution testing.
- The code is explicitly bootstrap-friendly: it avoids relying on higher-level builtins and keeps its own string helpers for early runtime use.
