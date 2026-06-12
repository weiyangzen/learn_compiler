# Research: sources/cmake/Source/cmExtraCodeLiteGenerator.cxx

## Purpose
Implements the deprecated CodeLite extra generator, producing workspace and project files from CMake projects or individual targets.

## Important APIs/Data Structures
- `Generate` writes the workspace file and chooses project granularity based on `CMAKE_CODELITE_USE_TARGETS`.
- `CreateProjectsByTarget` and `CreateProjectsByProjectMaps` generate project entries.
- `CollectSourceFiles`, `FindMatchingHeaderfiles`, `CreateFoldersAndFiles`, and `CreateProjectSourceEntries` assemble the source tree representation.
- `GetCodeLiteCompilerName`, `GetConfigurationName`, `GetBuildCommand`, `GetCleanCommand`, `GetRebuildCommand`, and `GetSingleFileBuildCommand` adapt build metadata to CodeLite.
- Mutable members `ConfigName`, `WorkspacePath`, and `CpuCount` influence output.

## Control Flow
`Generate` locates the root project to determine workspace paths and configuration naming, writes the workspace XML, and either treats each target as a separate project or reuses CMake project-map boundaries. Each project file collects source files into implementation vs non-implementation buckets, infers matching headers, emits nested virtual directories, and writes a CodeLite settings/configuration block with compiler, linker, debugger, and custom build commands. CPU count is detected dynamically to build parallel `make -j` commands for Makefile-based generators.

## Dependencies
- `cmsys::SystemInformation` for CPU discovery.
- `cmGeneratedFileStream`, `cmXMLWriter`, `cmSystemTools`, `cmGlobalGenerator`, `cmLocalGenerator`, and `cmGeneratorTarget`.
- `cmake` source/header-extension helpers.

## Integration Points
This generator uses the shared extra-generator base and reads target/source metadata from the normal generation graph. It adapts either whole-project or per-target views depending on a global setting, which is a notable integration knob relative to the other IDE generators.

## Risks
- `CpuCount` is computed as logical CPUs multiplied by physical CPUs, which can overshoot practical parallelism significantly.
- `GetRebuildCommand` concatenates clean and build with `&&`, which is shell-dependent.
- Single-file build support exists only for Unix/MinGW makefile generators.
- Project type is overwritten while iterating targets in project-map mode, so mixed-target projects may inherit the last seen buildable type.

## Test/Build Signals
Useful tests would validate workspace generation in both project modes, project virtual-directory structure, command generation for Ninja vs makefile generators, and platform-specific single-file build behavior.
