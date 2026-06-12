# Research: sources/cmake/Source/cmExportTryCompileFileGenerator.h

## Purpose
Declares the specialized export generator used to write imported target data for `try_compile` projects.

## Important APIs/Data Structures
- Inherits from `cmExportCMakeConfigGenerator`.
- Constructor accepts the global generator, seed target names, makefile, and active languages.
- Overrides message/diagnostic emission and `GenerateMainFile`.
- Declares `PopulateProperties`, `FindTargets`, `InstallNameDir`, `GetFileSetDirectories`, and `GetFileSetFiles`.
- Stores pending exports in `Exports`, active config in `Config`, and the enabled language list in `Languages`.

## Control Flow
Callers build the object, optionally set `Config`, and then trigger the inherited export-file generation path. The overrides intentionally disable some normal export behaviors (`ComplainAboutDuplicateTarget`, `HandleMissingTarget`, `GenerateImportTargetsConfig`) because try-compile export is a narrow internal serialization path.

## Dependencies
- `cmDiagnostics` and `cmExportCMakeConfigGenerator`.
- Forward declarations for `cmGeneratorTarget`, `cmGlobalGenerator`, and `cmMakefile`.

## Integration Points
This class is part of the internal bridge between `try_compile` and normal imported-target export code. It reuses the standard config-generator API while constraining behavior to the reduced needs of generated try-compile projects.

## Risks
- Several inherited hooks are stubbed out, which keeps the implementation compact but shifts error handling to callers or other layers.
- Language-sensitive evaluation depends on `Languages` being populated correctly at construction time.
- Returning empty C++ module directory/config information means module-heavy try-compile exports may need further upstream support.

## Test/Build Signals
Compilation validates superclass override compatibility. Runtime tests should focus on language selection, config propagation, file-set export, and graceful handling of dependency discovery during try-compile generation.
