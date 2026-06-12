# Research: sources/gcc/gcc/m2/pge-boot/GM2RTS.h

## Purpose
This header exposes the main bootstrap runtime-system interface used by generated GNU Modula-2 code. It covers module lifecycle management, fatal error handling, basic string-length support, and a broad set of helper raisers for specific runtime exceptions.

## Important APIs/data structures
- `M2RTS_ArgCVEnvP` wraps init/fini callbacks with `(argc, argv, envp)`.
- Module lifecycle functions: `M2RTS_ConstructModules`, `DeconstructModules`, `RegisterModule`, and `RequestDependant`.
- Procedure-registration functions: `InstallInitialProcedure`, `ExecuteInitialProcedures`, `InstallTerminationProcedure`, `ExecuteTerminationProcedures`.
- Process termination and diagnostics: `Terminate`, `HALT`, `Halt`, `HaltC`, `ExitOnHalt`, and `ErrorMessage`.
- `M2RTS_Length` implements runtime `LENGTH` evaluation when compile-time folding is not possible.
- The many `...Exception` functions provide typed entry points for compiler-generated runtime checks.

## Control flow
Generated code uses this header as its central runtime contract. Modules register themselves and their dependency callbacks during startup, then the application or runtime invokes construction and destruction. Error conditions either format a diagnostic and terminate or raise a specific Modula-2 exception through the corresponding helper.

## Dependencies
- `stdbool.h`
- `GSYSTEM.h`
- C/C++ ABI guards

## Integration points
- `GM2Dependent` implements module ordering underneath this facade.
- `GRTExceptions` and `GM2EXCEPTION` back the exception raisers.
- Compiler-generated range, subscript, NIL, case, and division checks can all lower to the exception helper functions declared here.

## Risks
- The API mixes hard termination (`HALT`, `Terminate`) with raisable exceptions, so callers must know which semantics they need.
- Almost all payload arguments are `void *`, which preserves bootstrap compatibility but weakens type checking.
- The set of declared exception helpers is wide enough that enum mapping drift in `GM2EXCEPTION` would be costly.

## Test/build signals
- The large header surface is a good proxy for generated-code/runtime coupling; interface regressions here would ripple broadly.
- `__attribute__((noreturn))` annotations are important for control-flow correctness and optimizer expectations.
- The header is generated from `M2RTS.def`, so authoritative changes belong in the Modula-2 source.
