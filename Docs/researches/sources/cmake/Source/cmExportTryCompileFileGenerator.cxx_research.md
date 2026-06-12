# Research: sources/cmake/Source/cmExportTryCompileFileGenerator.cxx

## Purpose
Implements export-file generation for `try_compile` use cases, where CMake needs to synthesize imported target information for a limited set of already-generated targets and their transitive dependencies.

## Important APIs/Data Structures
- Constructor calls `cmGlobalGenerator::CreateImportedGenerationObjects` to seed `Exports`.
- `GenerateMainFile` emits import target code and interface properties.
- `FindTargets` evaluates target properties in a try-compile context and discovers referenced targets.
- `PopulateProperties` copies relevant properties into an `ImportPropertyMap` and expands dependency targets.
- `InstallNameDir`, `GetFileSetDirectories`, and `GetFileSetFiles` adapt path/file-set export details.

## Control Flow
The constructor captures language and seed targets. `GenerateMainFile` then processes `Exports` like a work stack: pop a target, emit its import code, scan built-in transitive properties for each language, and collect interface properties. `FindTargets` evaluates property generator expressions using a synthetic executable target (`try_compile_dummy_exe`) and a DAG checker so target references can be discovered without a full normal-target evaluation path. Newly seen targets are pushed back into `Exports`, giving the generator a transitive walk over dependency edges.

## Dependencies
- `cmExportCMakeConfigGenerator` superclass logic for import-code emission.
- Generator-expression stack: `cmGenEx::Context`, `cmGeneratorExpression`, `cmGeneratorExpressionDAGChecker`.
- `cmGlobalGenerator`, `cmGeneratorTarget`, `cmTarget`, and `cmOutputConverter`.
- `cmGeneratorFileSet` for file-set path/file export.

## Integration Points
This file is a specialized adapter between the normal export subsystem and CMake’s internal `try_compile` flow. It relies on imported-generation objects created by the global generator and feeds standard import-property emission routines from `cmExportCMakeConfigGenerator`.

## Risks
- `HandleMissingTarget` and duplicate-target complaints are intentionally no-ops here, so missing-edge diagnostics are weaker than in full export generation.
- Generator-expression evaluation uses a dummy executable head target, which is pragmatic but may not perfectly mirror all real consumption contexts.
- Messages are written directly through `cmSystemTools`, so failures surface as console diagnostics rather than makefile-bound errors.

## Test/Build Signals
Useful validation would include `try_compile` scenarios with transitive interface properties, file sets, imported dependencies, and install-name handling on Apple platforms. Build correctness here depends on the generator-expression stack and export-config superclass staying API-compatible.
