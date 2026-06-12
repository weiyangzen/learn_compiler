# Research: sources/gcc/gcc/m2/pge-boot/GM2Dependent.h

## Purpose
This header defines the bootstrap-facing C interface for GNU Modula-2 runtime module dependency management. It exposes the operations needed to register modules, describe import relationships, execute module construction and destruction, and register pre-main and shutdown procedures.

## Important APIs/data structures
- `PROC` wraps a `void (*)(void)` callback used for dependency walkers and init/termination procedure lists.
- `M2Dependent_ArgCVEnvP` wraps a module init/fini callback with signature `(int argc, void *argv, void *envp)`.
- `M2Dependent_ConstructModules` and `M2Dependent_DeconstructModules` are the top-level lifecycle entry points.
- `M2Dependent_RegisterModule` records a module name, library name, init/fini callbacks, and a dependency callback.
- `M2Dependent_RequestDependant` records that one module depends on another.
- `M2Dependent_InstallInitialProcedure` / `M2Dependent_ExecuteInitialProcedures` manage callbacks executed before the application module body.
- `M2Dependent_InstallTerminationProcedure` / `M2Dependent_ExecuteTerminationProcedures` manage reverse-order shutdown callbacks.

## Control flow
The interface suggests a two-phase lifecycle. Generated constructors first call `M2Dependent_RegisterModule`, dependency callbacks later call `M2Dependent_RequestDependant`, and the runtime finally calls `M2Dependent_ConstructModules` to resolve ordering and run init callbacks. Shutdown follows the reverse path through `M2Dependent_DeconstructModules` and the termination-procedure API.

## Dependencies
- C `stdbool.h`
- `GSYSTEM.h`
- C/C++ ABI bridging via `extern "C"`

## Integration points
- `GM2RTS` exposes a higher-level runtime facade over this API.
- Generated module constructors/finalizers are expected to call these functions.
- Dependency callbacks passed in as `PROC` are the mechanism by which each module declares its imports.

## Risks
- The interface is intentionally untyped: module names, library names, `argv`, and `envp` are all `void *`, so correctness depends on callers using the expected string and vector layouts.
- Ordering semantics depend on external discipline; the header does not express whether duplicate registrations, cycles, or missing dependencies are fatal.
- The API is global-state oriented, which implies non-reentrancy and likely no thread isolation.

## Test/build signals
- The file is generated from `M2Dependent.def`, so edits belong in the Modula-2 source rather than this header.
- The bootstrap C ABI is stable and minimal, which is a signal that other generated bootstrap units can include it without C++ name-mangling issues.
- The pairing with `GM2Dependent.cc` indicates this header is part of the bootstrap runtime rather than compiler-only code.
