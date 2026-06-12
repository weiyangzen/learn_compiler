# Research: sources/cmake/Source/cmLocalUnixMakefileGenerator3.cxx

## Purpose
This file implements CMake’s local Unix Makefiles generator for one directory. It writes the directory `Makefile`, target convenience rules, dependency-tracking metadata, cleanup scripts, and special build/test helper targets used by the global Unix make backend.

## Important APIs/Data Structures
- `Generate()` is the main entry point. It computes user-visible options like color and source-rule suppression, invokes `cmMakefileTargetGenerator` for each target, then writes the local `Makefile` and `CMakeDirectoryInformation.cmake`.
- `WriteLocalMakefile`, `WriteLocalAllRules`, `WriteLocalMakefileTargets`, `WriteObjectConvenienceRule`, and `WriteMakeRule` are the core emission path for target aliases, object/preprocess/assembly convenience rules, and the root/default target structure.
- `UpdateDependencies`, `ScanDependencies`, and `CheckMultipleOutputs` implement incremental dependency maintenance using `depend.make`, `depend.internal`, compiler-generated dependency files, and rescan triggers.
- `AppendCustomCommand`, `AppendCustomCommands`, `AppendCustomDepends`, `AppendCleanCommand`, and `AppendDirectoryCleanCommand` lower custom commands and clean rules into shell-ready make recipes.
- `ImplicitDepends`, `CommandsVisited`, `LocalHelp`, and the `LocalObjectInfo`/`LocalObjectEntry` structs are the key local state used to track dependency scanning inputs, already-emitted custom command sources, and help/object target metadata.

## Control Flow
- Generation first records build-mode flags such as `CMAKE_COLOR_MAKEFILE`, `CMAKE_SKIP_PREPROCESSED_SOURCE_RULES`, and `CMAKE_SKIP_ASSEMBLY_SOURCE_RULES`.
- It then walks targets in generator-defined order, unions previously visited custom-command sources from direct dependencies, and delegates target-rule emission to `cmMakefileTargetGenerator`.
- `WriteLocalMakefile` emits the directory `Makefile`, including the default target, convenience aliases, local or global rules depending on whether the directory is the root, object-level helper rules, the help target, and trailing special targets.
- `WriteDirectoryInformationFile` emits the directory metadata consumed later by dependency scanners, including relative path roots and include regexes.
- During command-line dependency update mode, `UpdateDependencies` decides whether to rescan based on timestamp comparisons between `DependInfo.cmake`, `depend.internal`, `CMakeDirectoryInformation.cmake`, and compiler-generated dependency sources; if rescanning is needed, `ScanDependencies` recreates dependency files language by language.

## Dependencies
- Depends on `cmGlobalUnixMakefileGenerator3` for path conversion, target ordering, convenience/help rule emission, progress reporting, and generator-wide settings.
- Uses `cmMakefileTargetGenerator` subclasses to emit target-specific build fragments rather than embedding compile/link rule generation here.
- Integrates with dependency engines `cmDependsC`, `cmDependsFortran`, `cmDependsJava`, and `cmDependsCompiler`.
- Uses `cmGeneratedFileStream`, `cmSystemTools`, `cmFileTimeCache`, `cmScriptGenerator`, and `cmInstrumentation` for file output, timestamp checks, cleanup scripts, and optional instrumentation startup commands.

## Integration Points
- Reads and writes directory-scoped files under `CMakeFiles/`, especially `build.make`, `Makefile2`, `CMakeDirectoryInformation.cmake`, `depend.make`, `compiler_depend.make`, and clean scripts.
- Consumes target metadata from `cmGeneratorTarget` for sources, languages, relink-before-install decisions, custom commands, and object naming.
- Honors project properties and cache variables such as `ADDITIONAL_CLEAN_FILES`, `CMAKE_DEPENDS_IN_PROJECT_ONLY`, `CMAKE_MULTIPLE_OUTPUT_PAIRS`, `CMAKE_MAKE_SYMBOLIC_RULE`, and generator-specific shell/workaround flags.

## Risks
- Dependency update correctness is spread across timestamp logic, directory metadata, scanner selection, and compiler-generated dependency consolidation; regressions here tend to surface as stale or excessive rebuilds.
- Cross-platform shell handling is fragile: Watcom, NMake, Borland, Windows shell, and GNU make jobserver paths all have specialized logic.
- Object convenience targets and source-rule suppression depend on language classification; new languages or extensions can miss preprocess/assembly helper coverage.
- The generator writes many auxiliary scripts and make fragments; partial file-write or copy-if-different edge cases can be difficult to debug in incremental builds.

## Test/Build Signals
- Emits canonical files like `Makefile`, `depend.make`, `compiler_depend.make`, `CMakeDirectoryInformation.cmake`, `cmake_clean*.cmake`, and `generate` helper rules, which are strong integration-test artifacts.
- Explicit support for colorized echo, instrumentation startup, jobserver awareness, and per-language dependency includes suggests coverage should include user-facing build output and parallel-build behavior.
- Timestamp-driven rescans and multiple-output cleanup behavior are direct signals for incremental-rebuild regression tests.
- Help-target population, object convenience rules, and preprocessed/assembly helper rules provide generator-output snapshot points for IDE/tooling integrations such as Eclipse.
