# Research: sources/cmake/Source/cmLocalVisualStudioGenerator.h

## Purpose
This header defines the abstract base class for local Visual Studio generators. It concentrates the shared services that all Visual Studio directory generators need while leaving project-format specifics to derived classes.

## Important APIs/Data Structures
- Pure virtuals `IsVFProj()` and `ComputeLongestObjectDirectory(...)` are the main format-specific hooks required from derived classes.
- `ConstructScript(...)` and `FinishConstructScript(...)` provide the common custom-command script interface.
- `ComputeObjectFilenames(...)`, `GetObjectOutputRoot(...)`, and `AlwaysUsesCMFPaths()` expose the shared object-layout and path semantics.
- `MaybeCreateImplibDir(...)`, `ReportErrorLabel()`, `GetReportErrorLabel()`, and `CustomCommandUseLocal()` are protected extension points for derived generators.

## Control Flow
- The class is structured as a service layer: derived generators call into it for object-file naming and script construction while overriding a small set of behavior hooks.
- The protected helpers indicate that pre-link/import-library setup and custom-command scoping are intentionally centralized but customizable.

## Dependencies
- Inherits from `cmLocalGenerator`.
- Depends on `cmGlobalVisualStudioGenerator`, `cmCustomCommand`, `cmCustomCommandGenerator`, `cmGeneratorTarget`, `cmSourceFile`, `cmObjectLocations`, and `VsProjectType`.

## Integration Points
- Serves as the base for both legacy VCProj and newer VS10-style local generators.
- Bridges local generator APIs to Visual Studio-specific concerns like project type, batch-script labels, and import-library directory handling.

## Risks
- Abstract base behavior is shared widely, so regressions here affect all Visual Studio generator variants.
- The class hides Windows-specific assumptions behind seemingly generic APIs; non-obvious coupling can make derived-class changes risky.

## Test/Build Signals
- Because derived generators inherit script and object-name logic from this class, generator tests across multiple VS versions should implicitly validate it.
- The abstract hooks suggest coverage should confirm that derived overrides for error labels, local script scope, and longest-object-directory computation are honored.
