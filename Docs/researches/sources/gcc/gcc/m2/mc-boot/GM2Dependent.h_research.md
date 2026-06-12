# Research: sources/gcc/gcc/m2/mc-boot/GM2Dependent.h

## Purpose
`GM2Dependent.h` declares the runtime module-dependency and lifecycle-ordering API for GNU Modula-2.

## Important APIs/data structures
- Declares the constructor/destructor sequencing entry points `M2Dependent_ConstructModules` and `M2Dependent_DeconstructModules`.
- Declares registration and dependency APIs `M2Dependent_RegisterModule` and `M2Dependent_RequestDependant`.
- Declares initial/termination procedure management APIs `M2Dependent_InstallTerminationProcedure`, `M2Dependent_ExecuteInitialProcedures`, `M2Dependent_InstallInitialProcedure`, and `M2Dependent_ExecuteTerminationProcedures`.
- Defines `M2Dependent_ArgCVEnvP`, a procedure-record wrapper for functions taking `(argc, argv, envp)`.

## Control flow
- The interface expresses the full lifecycle pipeline: register modules, optionally request dependencies, construct them in resolved order, then deconstruct them in reverse order.
- Separate initial and termination procedure hooks show that not all startup/shutdown work is tied directly to module constructors and finalizers.

## Dependencies
- Includes `config.h`, `system.h`, `GSYSTEM.h`, and `<stdbool.h>`.
- Uses the generated `_M2Dependent_C` / `EXTERN` declaration pattern.

## Integration points
- Generated module scaffolding includes this header to register itself and to participate in runtime construction order.
- Runtime subsystems that need pre-main or post-main hooks can install procedures through this interface without becoming full modules in the dependency graph.

## Risks
- The API takes raw `void*` names and library identifiers, so correctness depends on callers passing consistent string representations.
- Ordering correctness is entirely dependent on runtime discipline; the header offers no type-level guarantees around registration completeness or uniqueness.

## Test/build signals
- The procedure-record ABI declared here is central to generated constructor/finalizer linkage, making this header a critical build contract for the Modula-2 runtime.
