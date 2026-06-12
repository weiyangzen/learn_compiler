# Research: sources/cmake/Source/cmDependsFortran.h

## Purpose
Declares the Fortran-specific dependency scanner that extends `cmDepends` with module parsing, module lookup, and module stamp management.

## Important APIs/Data Structures
- Constructors for a default/checking instance and a scanning instance tied to a local generator.
- Overrides `WriteDependencies` and `Finalize`.
- Module-resolution helpers: `LocateModules`, `MatchLocalModules`, `MatchRemoteModules`, `ConsiderModule`, `FindModule`, `WriteDependenciesReal`.
- Static utilities: `CopyModule` and `ModulesDiffer`.
- Stores compiler identity, submodule naming separators/extensions, preprocessor definitions, and a `cmDependsFortranInternals` implementation object.

## Control Flow
The design separates scanning from final emission: parse source facts first, then finalize once module providers and requirements across the target graph are known.

## Dependencies
Depends on the `cmDepends` base class and forward declarations for `cmFortranSourceInfo`, internals, and the local generator.

## Integration Points
This class is used by Fortran Makefile dependency generation and by the `cmake_copy_f90_mod` helper path that copies stable module stamp files after compilation.

## Risks
The header reveals substantial hidden state inside the internals object, so correctness depends on coordinated sequencing between parsing and finalization. Static module-copy helpers also need to stay aligned with emitted makefile rules.

## Test/Build Signals
Tests should cover both instance modes, module file naming, linked-target module lookup, and the static helper behavior across compiler IDs.
