# Research: sources/gcc/gcc/m2/mc-boot/GM2Dependent.cc

## Purpose
`GM2Dependent.cc` implements runtime module dependency ordering for GNU Modula-2. It tracks registered modules, resolves dependency relationships, controls constructor/finalizer order, and manages auxiliary initial/termination procedure lists.

## Important APIs/data structures
- Public APIs are `M2Dependent_ConstructModules`, `M2Dependent_DeconstructModules`, `M2Dependent_RegisterModule`, `M2Dependent_RequestDependant`, `M2Dependent_InstallTerminationProcedure`, `M2Dependent_ExecuteInitialProcedures`, `M2Dependent_InstallInitialProcedure`, and `M2Dependent_ExecuteTerminationProcedures`.
- The central structure is `M2Dependent__T2` (`M2Dependent_ModuleChain`), which stores module name, library name, init/fini procedure records, dependency metadata, and doubly linked-list pointers.
- Dependency state is tracked with `M2Dependent_DependencyState`: `unregistered`, `unordered`, `started`, `ordered`, and `user`.
- Module lists are stored in the global `Modules` array indexed by dependency state. Initial and termination hooks are maintained in doubly linked `M2Dependent_ProcedureList` chains.
- Debug/trace behavior is controlled by global booleans such as `ModuleTrace`, `DependencyTrace`, `PreTrace`, `PostTrace`, and `ForceTrace`.

## Control flow
- `_M2_M2Dependent_init` calls `CheckInitialized`, which lazily runs `Init` once because this module may be entered by C++ global constructors before main.
- `Init` clears all module-state lists, initializes procedure lists, and reads tracing flags from `GCC_M2LINK_RTFLAG` via `SetupDebugFlags`.
- `M2Dependent_RegisterModule` ensures initialization, checks for duplicate registration, and appends a new module record onto the `unordered` list using `CreateModule` and `moveTo`.
- `M2Dependent_RequestDependant` forwards to `PerformRequestDependant`, which can mark dependency relationships between modules and libraries during dynamic initialization.
- `M2Dependent_ConstructModules` is the main startup driver. It marks the application module, dumps optional pre/post traces, resolves dependencies, applies any forced ordering from the override string, checks application placement, then walks the ordered list invoking module init procedures. If the current module is the application, it executes installed initial procedures just before the application init.
- `M2Dependent_DeconstructModules` performs shutdown in reverse order: execute installed termination procedures first, then walk the ordered module list backwards calling each fini procedure.
- Initial and termination procedures are appended in registration order but executed in reverse via `ExecuteReverse`.

## Dependencies
- `GStorage` provides heap allocation for module and procedure-chain records.
- `Glibc` provides environment access and low-level C-string support.
- `GASCII` and `GStrLib` support string parsing/comparison and trace formatting decisions.
- The file relies on generated `PROC` and `M2Dependent_ArgCVEnvP` procedure-record conventions for calling constructors, destructors, and dependency callbacks.

## Integration points
- This module is the glue between generated module registration code and runtime startup/shutdown sequencing.
- `GFIO.cc` indirectly integrates through `M2RTS_InstallTerminationProcedure`, which likely routes into this dependency/termination infrastructure.
- Environment variable `GCC_M2LINK_RTFLAG` gives external tooling or users a way to turn on runtime tracing without recompilation.
- The override-order string passed to `M2Dependent_ConstructModules` is an external control point for forced module ordering.

## Risks
- The subsystem is stateful and global. Duplicate registration, missing application registration, or partially ordered chains can all change startup/shutdown behavior in non-local ways.
- Dependency resolution relies on string identity for module and library names; malformed names or library mismatches can silently produce wrong ordering.
- The lazy initialization pattern is necessary for constructor-time use, but it also means ordering bugs around early calls are easy to miss.
- Trace and force behavior is configured through ad hoc environment-string parsing, which is permissive and easy to mistype.
- The linked-list and state-machine logic is intricate enough that regressions are likely to appear as initialization-order bugs rather than immediate crashes.

## Test/build signals
- The presence of explicit `_M2_M2Dependent_init`/`_fini` hooks, constructor-time comments, and application ordering checks shows this file is exercised by full runtime startup rather than isolated function calls.
- Trace hooks, duplicate-registration warnings, and override-order handling are concrete signals that integration tests around module ordering are more valuable than pure unit tests.
