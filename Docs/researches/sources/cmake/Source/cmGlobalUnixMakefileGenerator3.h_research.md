# Research: sources/cmake/Source/cmGlobalUnixMakefileGenerator3.h

## Purpose
`cmGlobalUnixMakefileGenerator3.h` declares the global generator interface for CMake’s Unix Makefiles backend. It defines the generator’s public identity, capability surface, target naming conventions, makefile-path conversion helpers, recursive-rule emission helpers, progress-tracking structures, and compile-command capture entry points.

## Important APIs and data structures
- Generator identity and factory:
  - `GetName()`, `GetActualName()`, `GetDocumentation()`, `NewFactory()`
  - `SupportsToolset()` and `SupportsPlatform()` both return `false`, which tells the shared generator factory that this backend does not implement those selection dimensions.
- Primary lifecycle methods:
  - `CreateLocalGenerator(cmMakefile*)`
  - `EnableLanguage(...)`
  - `Configure()`
  - `Generate()`
  - `GenerateBuildCommand(...)`
- Regeneration and top-level makefile writers:
  - `WriteMainMakefile2()`
  - `WriteMainCMakefile()`
  - `WriteMainCMakefileLanguageRules(...)`
- Rule-emission helpers:
  - `WriteHelpRule(...)`
  - `WriteConvenienceRules(...)`
  - `WriteConvenienceRules2(...)`
  - `WriteDirectoryRule2(...)`
  - `WriteDirectoryRules2(...)`
- Capability and path APIs:
  - depfile and linker-dependency support queries
  - `SupportsCompilerDependencies()`
  - `SupportsLongLineDependencies()`
  - `GetEmptyRuleHackCommand()`
  - `GetEmptyRuleHackDepends()`
  - `ConvertToMakefilePath(...)`
  - short-object-name and IPO support
  - `ComputeTargetObjectDirectory(...)`
- Progress tracking:
  - `RecordTargetProgress(cmMakefileTargetGenerator*)`
  - nested `TargetProgress` with `NumberOfActions`, `VariableFile`, `Marks`, and `WriteProgressVariables(...)`
  - `ProgressMapType`
  - `CountProgressMarksInTarget(...)` and `CountProgressMarksInAll(...)`
  - `InitializeProgressMarks()`
- Additional important data members:
  - syntax/configuration knobs `IncludeDirective`, `LineContinueDirective`, `DefineWindowsNULL`, `PassMakeflags`, `UnixCD`
  - make-compatibility flags `ToolSupportsCompilerDependencies`, `ToolSupportsLongLineDependencies`
  - compatibility hacks `EmptyRuleHackDepends`, `EmptyRuleHackCommand`
  - `CommandDatabase` for `compile_commands.json`
  - `DirectoryTargetsMap` for directory-level aggregation.

## Control flow
1. The header shows a generator designed around recursive make structure rather than a single monolithic file.
2. Public lifecycle methods indicate the high-level sequence:
  - create local generators,
  - enable languages,
  - configure,
  - generate main files and helper rules,
  - synthesize runtime build commands.
3. The presence of both `WriteConvenienceRules` and `WriteConvenienceRules2`, plus `WriteDirectoryRule2` / `WriteDirectoryRules2`, shows that rule emission is split into target-level and directory-level passes.
4. Progress tracking is an explicit first-class control path:
  - target generators report action counts through `RecordTargetProgress()`;
  - the global generator later computes mark counts recursively across dependency closures.
5. The target-name hook overrides (`all`, `install`, `install/local`, `install/strip`, `preinstall`, `test`, `package`, `package_source`, `rebuild_cache`, `clean`) show how this backend plugs into shared CMake target conventions.
6. `GenerateBuildCommand(...)` and `GetBuildIgnoreErrorsFlag()` indicate that runtime build invocation is part of the global generator contract, not a separate wrapper layer.

## Dependencies
- Inherits from `cmGlobalCommonGenerator`.
- Declares collaboration with `cmLocalUnixMakefileGenerator3`, `cmLocalGenerator`, `cmMakefileTargetGenerator`, `cmGeneratorTarget`, `cmGeneratedFileStream`, `cmMakefile`, and `cmake`.
- Uses `cmStateSnapshot` for directory-level aggregation keys.
- Relies on standard containers including `map`, `set`, `vector`, and `unique_ptr`.

## Integration points
- `CreateLocalGenerator()` integrates the global generator with `cmLocalUnixMakefileGenerator3`, which is responsible for directory-local makefiles and lower-level target/source rules.
- `RecordTargetProgress()` provides the integration seam between lower-level target generators and the global progress-reporting pass.
- `AddCXXCompileCommand(...)` exposes the hook that lower-level compilation emitters use to populate `compile_commands.json`.
- Capability functions such as depfile support, linker dependency support, and short-object-name support inform other parts of CMake whether certain optimizations or features can be used with this backend.
- The recursive rule helpers integrate with the inherited directory-target computation logic in `cmGlobalCommonGenerator`.

## Risks
- The header exposes several behavior flags that vary by make implementation. The correctness of emitted makefiles depends on implementation code honoring these flags consistently.
- Directory aggregation uses `cmStateSnapshot` keys. If lifecycle ordering leaves snapshot-derived maps stale, directory-level “all” and progress counts can drift from actual target membership.
- The mix of public mutable syntax knobs and protected/private helper methods makes subclassing possible but also fragile if a derived make generator changes only some conventions.
- Because the runtime build-command path is part of the same class, mismatches between generated files and generated invocation flags can create backend-specific failures.

## Test/build signals
- Stable build target naming is declared directly in this header: `all`, `install`, `test`, `package`, `clean`, and related helper targets.
- Capability signals exposed to the rest of CMake include:
  - `SupportsCustomCommandDepfile()`
  - `SupportsLinkerDependencyFile()`
  - `IsGNUMakeJobServerAware()`
  - `SupportsCompilerDependencies()`
  - `SupportsLongLineDependencies()`
  - `SupportsShortObjectNames()`
  - `IsIPOSupported()`
- `GetBuildIgnoreErrorsFlag()` returning `-i` is a concrete runtime build signal for how this backend requests “ignore errors” behavior from the make tool.
- The presence of `CommandDatabase` and `AddCXXCompileCommand()` signals optional `compile_commands.json` generation support.
