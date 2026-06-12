# Research: sources/cmake/Source/cmLocalVisualStudio7Generator.h

## Purpose
This header declares the local generator responsible for legacy Visual Studio project-file emission. It exposes project generation, source grouping, target typing, GUID import, and legacy VCProj/VFProj-specific helper APIs.

## Important APIs/Data Structures
- `Generate()`, `AddHelperCommands()`, and `GenerateTarget(...)` define the high-level generation flow.
- `SetBuildType(...)`, `GetTargetDirectory(...)`, `CreateVCProjBuildRule()`, `WriteStampFiles()`, and `ComputeLongestObjectDirectory(...)` shape target layout and regeneration behavior.
- `ReadAndStoreExternalGUID(...)` is the extension point for external project references.
- `BuildType`, `cmVS7GeneratorOptions`, `SourcesVisited`, and the opaque `Internal` implementation pointer are the core declared data structures.
- Numerous private writers such as `WriteVCProjHeader/Footer/File`, `WriteConfigurations`, `WriteConfiguration`, `WriteGroup`, `WriteCustomRule`, `OutputTargetRules`, and project-start helpers show that the class owns nearly the full XML-emission pipeline.

## Control Flow
- The API implies a staged generator: helper-command setup, per-target project generation, per-config emission, grouped source emission, then footer/finalization.
- `GetSourcesVisited(...)` indicates custom-command source deduplication is tracked per target across generation.
- The class layout separates public orchestration from private XML writers and tool emitters, with `EventWriter` and Fortran-specific helpers hidden inside the implementation.

## Dependencies
- Inherits from `cmLocalVisualStudioGenerator`.
- Depends on `cmVisualStudioGeneratorOptions`, `cmGeneratorTarget`, `cmSourceFile`, `cmSourceGroup`, `cmSourceGroupFiles`, and `cmStateTypes`.
- Exposes integration with Fortran support through `IsVFProj()` and the forward-declared `cmLocalVisualStudio7GeneratorFCInfo`.

## Integration Points
- Works with global Visual Studio generators for GUIDs, project version/platform data, and solution integration.
- Acts as the local source/project serializer that target and source metadata ultimately flow through.
- Supports external project references and custom build rules, making it an integration node between native CMake targets and non-CMake Visual Studio content.

## Risks
- Large private API surface suggests tight coupling between declaration and implementation details; changes to helper signatures can ripple through many call sites.
- Dual support for C/C++ VCProj and Intel Fortran VFProj increases branching and compatibility complexity.
- Per-target visited-source state can hide duplication bugs if not reset or propagated correctly.

## Test/Build Signals
- Public regeneration and target-directory APIs are suitable anchors for generator-output and rebuild-trigger tests.
- `IsVFProj()` and external GUID import signal that cross-language and mixed-solution scenarios are first-class test cases.
- The wide set of writer methods indicates golden-file project-generation tests remain the most direct validation path.
