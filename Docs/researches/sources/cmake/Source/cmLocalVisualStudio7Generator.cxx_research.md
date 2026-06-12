# Research: sources/cmake/Source/cmLocalVisualStudio7Generator.cxx

## Purpose
This file implements local generation of legacy Visual Studio project files (`.vcproj` and Intel Fortran `.vfproj`) for a single CMake directory. It builds project XML, source grouping, per-config tool settings, custom build rules, build events, regeneration hooks, and external-project GUID import.

## Important APIs/Data Structures
- `Generate()` is the top-level driver. It walks ordered local targets, merges visited custom-command sources from direct dependencies, generates per-target project files, and writes stamp/dependency files used to detect when regeneration is needed.
- `GenerateTarget(...)` selects output filename/type, writes the project through `WriteVCProjFile(...)`, and notifies the global generator when a project file was atomically replaced.
- `CreateVCProjBuildRule()` creates the custom command that re-runs CMake with `--check-stamp-file`, attaches dependencies on listfiles and glob-verification stamps, and uses terminal-capable UTF-8 custom-command settings.
- `WriteConfiguration(...)`, `OutputBuildTool(...)`, `OutputTargetRules(...)`, and `WriteCustomRule(...)` emit most configuration-specific XML: compiler/linker options, build events, custom commands, and tool selections.
- `AllConfigSources`, `cmLocalVisualStudio7GeneratorFCInfo`, and `cmLVS7GFileConfig` capture per-source, per-config compile flags, definitions, include directories, additional dependencies, object names, and excluded-from-build state.
- `cmLocalVisualStudio7GeneratorInternals`, `EventWriter`, and the VS7/Fortran/link flag tables support object/library emission and command-to-XML translation.

## Control Flow
- Helper setup starts in `AddHelperCommands()`, which imports GUIDs from `EXTERNAL_MSPROJECT` targets and patches global targets with synthetic custom-command sources so VS.NET 2003 reliably runs post-build steps.
- `Generate()` skips external project stubs, propagates visited source sets from direct dependencies, and emits one project file per in-build-system target.
- `WriteVCProjFile()` gathers generator configs, collects all-config sources, injects the CMakeLists regeneration source when appropriate, groups sources by source-group hierarchy, then writes project start/configurations/files/footer.
- Source emission goes through `WriteGroup()`, which recursively walks source groups, picks compiler/custom build tools from file type and language, emits per-file configurations, and guards custom-rule duplication with `SourcesVisited`.
- `WriteCustomRule()` expands a `cmCustomCommand` once per configuration into XML command text, dependencies, outputs, and optional fallback artificial dependencies.
- Project start/footer helpers emit GUIDs, SCC metadata, tool files, platform data, `VS_GLOBAL_*` properties, and Fortran-specific project typing.

## Dependencies
- Depends on `cmLocalVisualStudioGenerator` for shared script construction, import-library-directory creation, object-file naming, and error-label behavior.
- Relies on `cmGlobalVisualStudio7Generator`/`cmGlobalVisualStudioGenerator` for GUID management, target classification, extra flag tables, assembly tool enablement, and symbol-export command injection.
- Uses `cmGeneratorTarget`, `cmSourceFile`, `cmSourceGroup`, `cmGeneratorFileSet`, `cmCustomCommandGenerator`, `cmGeneratedFileStream`, `cmXMLParser`, and many flag-table-driven option helpers.
- Uses Windows APIs (`GetVolumeInformationA`) and Expat-backed XML parsing, reinforcing that this generator is Windows- and XML-centric.

## Integration Points
- Generates project files consumed by Visual Studio .NET / Intel Fortran IDEs and ties them back to solution-level GUIDs and SCC metadata.
- Integrates CMake regeneration through a synthetic project source and `generate.stamp` / `generate.stamp.depend` files under `CMakeFiles/`.
- Consumes source properties like `COMPILE_FLAGS`, `COMPILE_OPTIONS`, `COMPILE_DEFINITIONS[_<CONFIG>]`, `INCLUDE_DIRECTORIES`, `OBJECT_DEPENDS`, `HEADER_FILE_ONLY`, `UNITY_SOURCE_FILE`, and many Visual Studio-specific target properties.
- Connects build events with `PreBuild`, `PreLink`, `PostBuild`, module-definition export generation, and import-library directory creation.

## Risks
- The file mixes legacy VCProj behavior, Intel Fortran variants, custom build rules, and per-source config modeling in one large implementation, so small changes can ripple widely.
- XML emission correctness depends on many ad hoc escaping and tool-selection branches; malformed quoting or path escaping is a realistic failure mode.
- Custom command deduplication via `SourcesVisited` and regeneration-trigger injection via `CreateVCProjBuildRule()` are both stateful and easy to regress.
- Legacy feature support such as MASM/MARMASM, FAT-path checks, Windows CE, and Source Code Control attributes increases the compatibility surface far beyond common modern paths.

## Test/Build Signals
- Writes `generate.stamp` and `generate.stamp.depend`, which are strong signals for regeneration and glob-verification tests.
- Project-file replacement uses copy-if-different, making generated XML suitable for golden-file and no-op-regeneration tests.
- Coverage should include Fortran projects, external MS projects with imported GUIDs, custom build rules, source grouping, unity-build exclusions, and pre/post build events.
- The explicit `--compile-no-warning-as-error` and `--link-no-warning-as-error` forwarding in the regeneration rule is a concrete build-signal path tied to warning policy behavior.
