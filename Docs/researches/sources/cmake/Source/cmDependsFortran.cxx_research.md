# Research: sources/cmake/Source/cmDependsFortran.cxx

## Purpose
Implements Fortran dependency scanning, especially module and submodule tracking. It parses Fortran sources, records provided and required modules, writes object/module stamp dependencies, and generates cleanup metadata for provided modules.

## Important APIs/Data Structures
- `cmDependsFortranInternals` stores `TargetProvides`, `TargetRequires`, and per-object `cmFortranSourceInfo`.
- Main methods: `WriteDependencies`, `Finalize`, `LocateModules`, `MatchLocalModules`, `MatchRemoteModules`, `ConsiderModule`, `FindModule`, `WriteDependenciesReal`.
- Static helpers: `CopyModule` and `ModulesDiffer`.
- Uses `cmFortranParser`, `cmFortranCompiler`, and `cmGeneratedFileStream`.

## Control Flow
`WriteDependencies` parses each source with `cmFortranParser` into `cmFortranSourceInfo`. `Finalize` resolves required modules locally and across linked targets by reading `fortran.internal` metadata, then writes make/internal dependency rules. Provided modules get `.stamp` copy rules via `cmake_copy_f90_mod`, and target-level cleanup scripts are emitted for generated module artifacts.

## Dependencies
Depends on the Fortran parser, generator/makefile APIs, `cmOutputConverter`, filesystem helpers, and compiler-id specific module comparison logic.

## Integration Points
The file connects source parsing, linked-target metadata exchange, Makefile dependency emission, and the `cmake -E cmake_copy_f90_mod` helper command. It also reads target properties such as module output directories and intrinsic-module build flags.

## Risks
Fortran module behavior is compiler-specific, so `ModulesDiffer` contains format heuristics for GNU, Intel, and SunPro. Incorrect module resolution can break incremental builds subtly, especially across target boundaries or with unknown external modules.

## Test/Build Signals
There are many externally visible artifacts: `fortran.internal`, `cmake_clean_Fortran.cmake`, module stamp rules, and compiler-specific module-copy behavior. Comments reference known limitations and backward-compatibility branches, which are strong regression-test targets.
