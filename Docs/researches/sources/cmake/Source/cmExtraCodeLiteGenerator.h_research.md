# Research: sources/cmake/Source/cmExtraCodeLiteGenerator.h

## Purpose
Declares the deprecated CodeLite extra generator and the helper surface used to generate workspace/project XML plus custom build commands.

## Important APIs/Data Structures
- Inherits from `cmExternalMakefileProjectGenerator`.
- Protected state: `ConfigName`, `WorkspacePath`, and `CpuCount`.
- Helper methods cover compiler/config naming, build command construction, project creation modes, source collection, header inference, and virtual-directory emission.
- Public surface includes constructor, `GetFactory`, `Generate`, and project-file creation overloads.

## Control Flow
The class exposes two main orchestration paths: workspace generation through `Generate`, and project-file generation through overloaded `CreateNewProjectFile` methods for project-map and per-target modes.

## Dependencies
- Standard map/set/string/vector headers.
- Shared extra-generator base class and forward declarations for XML/source/target types.

## Integration Points
The generator can either treat CMake targets as first-class CodeLite projects or preserve CMake project-map grouping, making it one of the more configurable IDE adapters in this subset.

## Risks
- Mutable protected state means per-instance reuse across different workspaces/configs is not obviously safe.
- Many helper signatures expose container mutation directly, so output structure depends on caller ordering and side effects.

## Test/Build Signals
Compilation should cover forward declarations and override compatibility. Runtime tests should target both project-creation modes, command-string generation, and source-tree emission behavior.
