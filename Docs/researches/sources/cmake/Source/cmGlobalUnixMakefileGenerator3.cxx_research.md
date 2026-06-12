# Research: sources/cmake/Source/cmGlobalUnixMakefileGenerator3.cxx

## Purpose
`cmGlobalUnixMakefileGenerator3.cxx` implements CMake’s classic Unix Makefiles global generator. Its job is to generate the top-level `Makefile`, internal `CMakeFiles/Makefile2`, regeneration metadata in `CMakeFiles/Makefile.cmake`, target convenience rules, directory recursion rules, progress-tracking files, and `compile_commands.json` output for C++ compilation commands.

## Important APIs and data structures
- `cmGlobalUnixMakefileGenerator3::Generate()`: the core generation pass. It clears clang-tidy export-fixes tracking, invokes inherited generation, computes target progress totals, writes `progress.marks`, emits `Makefile2`, emits `Makefile.cmake`, finalizes the command database, and prunes unknown export-fixes files.
- `WriteMainMakefile2()`: emits the internal recursive make entrypoint file `CMakeFiles/Makefile2`, including special targets, directory rules, and target convenience rules.
- `WriteMainCMakefile()`: emits `CMakeFiles/Makefile.cmake`, which records generator identity, configure-time inputs, output files, byproducts, and per-target dependency info files used for regeneration checks.
- `WriteMainCMakefileLanguageRules(...)`: enumerates `DependInfo.cmake` files for in-build-system non-global targets.
- `WriteDirectoryRule2(...)` and `WriteDirectoryRules2(...)`: generate recursive `all`, `codegen`, `preinstall`, and `clean` rules for each directory target node returned by `ComputeDirectoryTargets()`.
- `WriteConvenienceRules2(...)`: emits target-facing rules such as `<target>/all`, `<target>/rule`, canonical `<target>`, `<target>/codegen`, and `<target>/clean`.
- `WriteHelpRule(...)`: assembles the `help` target by scanning local generators and categorizing project, global, and utility targets.
- Progress-related APIs:
  - `InitializeProgressMarks()`
  - `RecordTargetProgress(cmMakefileTargetGenerator*)`
  - `CountProgressMarksInTarget(...)`
  - `CountProgressMarksInAll(...)`
  - nested `TargetProgress::WriteProgressVariables(...)`
- `AddCXXCompileCommand(...)`: appends JSON entries to `compile_commands.json`.
- Important state:
  - `ProgressMap`: maps generator targets to progress bookkeeping.
  - `DirectoryTargetsMap`: maps directory snapshots to the set of targets considered when counting “all” progress marks.
  - `CommandDatabase`: lazily opened `compile_commands.json` stream.
  - behavior flags and hacks from the header such as `ToolSupportsCompilerDependencies`, `ToolSupportsLongLineDependencies`, `EmptyRuleHackDepends`, and `EmptyRuleHackCommand`.

## Control flow
1. Construction configures generator-wide defaults:
  - forces Unix-style paths,
  - sets `FindMakeProgramFile = "CMakeUnixFindMake.cmake"`,
  - enables color output,
  - toggles link-script use by platform,
  - initializes make-syntax knobs such as `IncludeDirective` and `LineContinueDirective`.
2. `EnableLanguage()` delegates to the generic global generator language enablement path and then resolves a concrete compiler for each enabled language except `NONE`.
3. `Configure()` ensures `CMAKE_EDIT_COMMAND` is initialized before running inherited configuration logic.
4. `Generate()` first clears clang-tidy export-fixes tracking and invokes `cmGlobalGenerator::Generate()`, which drives local-generator and target-level file generation. After that inherited pass:
  - it sums `ProgressMap` action counts;
  - writes each target’s progress variables and per-directory `progress.marks` file;
  - emits `CMakeFiles/Makefile2`;
  - emits `CMakeFiles/Makefile.cmake`;
  - closes `compile_commands.json` by writing the trailing `]` if the database was opened.
5. `WriteMainMakefile2()` emits:
  - the default target depending on `all`,
  - special top-level make targets,
  - directory recursion rules from `ComputeDirectoryTargets()`,
  - per-target convenience and helper rules,
  - special bottom-level targets.
6. `WriteMainCMakefile()` builds the regeneration dependency record:
  - gathers all contributing listfiles from all local generators,
  - optionally appends glob verification script and stamp,
  - sorts and deduplicates,
  - writes `CMAKE_MAKEFILE_DEPENDS`, `CMAKE_MAKEFILE_OUTPUTS`, `CMAKE_MAKEFILE_PRODUCTS`, and per-target dependency info references.
7. `WriteDirectoryRule2()` computes dependencies for a directory-level pass by collecting relevant target-level rules plus child-directory rules, then emits one recursive rule through the root local generator.
8. `WriteConvenienceRules2()` emits human-facing and internal target rules. It also injects regeneration prerequisites, progress commands, optional target messages, codegen rules, clean rules, and preinstall relink rules when required.
9. Progress bookkeeping is two-phase:
  - target generators call `RecordTargetProgress()` during lower-level emission;
  - the global pass later writes per-target variable files and aggregates counts recursively through direct target dependencies.

## Dependencies
- Core generator machinery: `cmGlobalCommonGenerator`, `cmGlobalGenerator`, `cmLocalGenerator`, `cmLocalUnixMakefileGenerator3`, `cmMakefile`, `cmMakefileTargetGenerator`, `cmGeneratorTarget`, `cmTarget`, `cmTargetDepend`, `cmState`, `cmStateSnapshot`.
- Output and path helpers: `cmGeneratedFileStream`, `cmOutputConverter`, `cmStringAlgorithms`, `cmSystemTools`.
- CMake runtime object: `cmake`, used for home-output paths, global settings, and glob verification data.
- The generated build system depends on a Unix-make-compatible tool discovered through `CMakeUnixFindMake.cmake`.

## Integration points
- This file relies on target- and source-level makefile emission performed by `cmLocalUnixMakefileGenerator3` and `cmMakefileTargetGenerator`; the global generator only wires those pieces together into recursive entry points.
- Regeneration integrates with the broader CMake build loop through `CMakeFiles/Makefile.cmake`, `cmake_check_build_system`, and optional glob verification artifacts.
- `compile_commands.json` integration is direct: lower-level compilation emission can call `AddCXXCompileCommand()` to contribute entries.
- Progress reporting integrates with generated helper commands such as `cmake -E cmake_progress_start` and per-target progress variable files.
- Target dependency wiring uses `GetTargetDirectDepends()` from the inherited graph model, so the emitted recursive make rules reflect CMake’s internal dependency graph rather than ad hoc filesystem ordering.

## Risks
- Recursive make generation is spread across directory rules, target rules, and hidden helper files. An inconsistency between these layers would be difficult to debug because the user-facing `Makefile` is intentionally thin.
- Progress bookkeeping depends on lower-level generators recording action counts correctly. Missing `RecordTargetProgress()` calls would skew progress percentages and `progress.marks`.
- `WriteMainCMakefile()` uses collected listfiles and byproducts as regeneration inputs. If a lower-level generator omits an output or byproduct, stale builds or missed regenerations are possible.
- Compatibility hacks such as `EmptyRuleHackDepends` and `EmptyRuleHackCommand` indicate portability edge cases across make implementations. Incorrect use would create fragile no-op rules.
- The command database writer appends raw JSON fragments incrementally. Structural correctness depends on exact open/comma/close sequencing across the whole generation pass.

## Test/build signals
- Documentation and identity signals:
  - generator name `"Unix Makefiles"`
  - generated internal files `CMakeFiles/Makefile2` and `CMakeFiles/Makefile.cmake`
- Regeneration signals:
  - `cmake_check_build_system` dependency injection when regeneration is not suppressed
  - optional inclusion of glob verification script and stamp in `CMAKE_MAKEFILE_DEPENDS`
- Progress signals:
  - per-target progress variable files
  - per-directory `CMakeFiles/progress.marks`
  - emitted `cmake -E cmake_progress_start` commands
- Build database signal:
  - creation of `compile_commands.json` when at least one compile command is recorded.
- Help and target-discovery signal:
  - generated `help` target enumerating `all`, `clean`, optional `depend` / `codegen`, and discovered project/global/utility targets.
