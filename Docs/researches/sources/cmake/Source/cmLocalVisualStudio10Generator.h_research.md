# Research: sources/cmake/Source/cmLocalVisualStudio10Generator.h

## Purpose
This header declares the Visual Studio 10 local generator specialization. It narrows the generic VS7-style local-generator API to the handful of behaviors that differ for VS10/MSBuild projects.

## Important APIs/Data Structures
- `ReadAndStoreExternalGUID(...)` is the main public specialization point for importing GUIDs from external projects.
- `ReportErrorLabel()` and `CustomCommandUseLocal()` customize command-script behavior inherited from `cmLocalVisualStudioGenerator`.
- `GenerateTarget(cmGeneratorTarget*)` is the single private override that swaps in the VS10 target generator implementation.

## Control Flow
- The declaration makes this class a thin adapter over `cmLocalVisualStudio7Generator`: most behavior is inherited, while target generation and a few custom-command details are overridden.
- `CustomCommandUseLocal()` returning `true` signals that VS10 custom-command scripts use the `setlocal`/`endlocal` path defined in the common Visual Studio base.

## Dependencies
- Inherits from `cmLocalVisualStudio7Generator`, so it still depends on the older Visual Studio local-generation framework.
- Exposes `cmGeneratorTarget`, `cmGlobalGenerator`, and `cmMakefile` as its core collaborators.

## Integration Points
- Connects the VS7-era local generator contract to VS10-specific target emission.
- Participates in the shared external-project GUID cache mechanism used by the broader Visual Studio solution generator.

## Risks
- Because the class overrides only a few hooks, implicit behavioral coupling to the VS7 implementation is high.
- Any mismatch between `CustomCommandUseLocal()` and the expectations of generated MSBuild project files can surface as custom-command execution failures.

## Test/Build Signals
- The small API surface suggests focused tests around external GUID import, custom-command script structure, and Fortran/non-Fortran target dispatch.
- Inheritance from the VS7 generator means regression tests should verify that VS10 overrides do not accidentally inherit outdated VCProj assumptions.
