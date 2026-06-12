# Research: sources/gcc/gcc/m2/gm2-libs/M2RTS.def

## Purpose

Core GNU Modula-2 runtime system surface for module construction order, process termination, error reporting, and compiler-generated runtime exception entry points.

## Important APIs/Data Structures

- `ArgCVEnvP = PROCEDURE (INTEGER, ADDRESS, ADDRESS)` captures module init/fini callbacks that receive `argc`, `argv`, and `envp`.
- `ConstructModules` and `DeconstructModules` own runtime startup and shutdown ordering across the application and libraries.
- `RegisterModule` and `RequestDependant` build the dependency graph the runtime uses to order module initialization.
- `InstallInitialProcedure`, `ExecuteInitialProcedures`, `InstallTerminationProcedure`, and `ExecuteTerminationProcedures` provide deferred lifecycle hooks.
- `Terminate`, `HALT`, `Halt`, `HaltC`, `ExitOnHalt`, and `ErrorMessage` define the runtime termination and fatal-reporting surface.
- `Length` is a compiler-facing helper used when string length cannot be folded at compile time.
- The many `*Exception` entry points are dedicated noreturn handlers for compiler-inserted checks such as nil pointers, loop bounds, and arithmetic failures.

## Control Flow

The interface implies startup registration before execution: modules are registered, dependencies are requested, `ConstructModules` orders initialization, and `ExecuteInitialProcedures` runs deferred startup hooks. Shutdown is the reverse path through `ExecuteTerminationProcedures`, `DeconstructModules`, `Terminate`, and `HALT`, while the many `*Exception` procedures are noreturn failure sinks used by compiler-generated checks.

## Dependencies

- `FROM SYSTEM IMPORT ADDRESS ;`

## Integration Points

- The interface composes with imported modules through the declared types or strings they provide, so downstream code is expected to pass values that already conform to those modules' contracts.
- Even without an explicit `EXPORT` section, the declared procedures and types form the module boundary that peer Modula-2 units consume.
- The presence of raw `ADDRESS` parameters indicates direct runtime or FFI integration points rather than purely type-safe Modula-2 composition.

## Risks

- Most integration points use raw `ADDRESS` parameters for module names, file names, and scope/message strings, so ABI mismatches or invalid pointers will surface late.
- Termination paths are intentionally asymmetric: `Terminate` explicitly does not run termination procedures, while `HALT` behavior depends on prior `ExitOnHalt` state.
- The large set of noreturn exception entry points makes coverage gaps easy if compiler-generated checks evolve without corresponding runtime support.

## Test/Build Signals

This file carries multiple `<* noreturn *>` contracts and compiler-facing hooks like `Length`, `HALT`, and the exception procedures. Good validation signals are compiler-generated code paths, startup/shutdown ordering tests, and runtime checks that verify exception messages preserve filename/line/column metadata.
