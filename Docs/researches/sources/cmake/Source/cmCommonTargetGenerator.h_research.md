# Research: sources/cmake/Source/cmCommonTargetGenerator.h

## Purpose
Declares `cmCommonTargetGenerator`, an abstract base that factors shared target-generation logic out of concrete Makefile and Ninja target generators.

## Important APIs/Data Structures
- Core members: `GeneratorTarget`, `Makefile`, `LocalCommonGenerator`, `GlobalCommonGenerator`, `ConfigNames`, `UseLWYU`.
- Public constructor/destructor and `GetConfigNames()`.
- Protected helper APIs: `GetFeature`, `AppendFortranFormatFlags`, `AppendFortranPreprocessFlags`, `AppendOSXVerFlag`, `GetFlags`, `GetDefines`, `GetIncludes`, `GetManifests`, `GetAIXExports`, `GenerateCodeCheckRules`, `GetCompilerLauncher`, `GetLinkedTargetDirectories`, `ComputeTargetCompilePDB`, `GetLinkerLauncher`, `HaveRequiredLanguages`.
- Pure virtual extension points: `AddIncludeFlags` and `GetClangTidyReplacementsFilePath`.
- Caching structures: `LinkedTargetDirs`, `ByLanguageMap`, `ByConfig`, `Configs`.

## Control Flow
- The class is designed as a partially implemented template method base: common logic lives here, while concrete generators supply include-flag formatting and clang-tidy fixes-file path rules.
- Internal config/language caches ensure repeated queries from derived generators do not recompute expensive target properties.
- The protected interface suggests derived classes are expected to build command lines by composing these helpers rather than reimplementing language/property logic.

## Dependencies
- Forward declarations for target/generator/source/makefile classes.
- Standard containers and functional/string support.
- `cmValue` for nullable feature/property queries.

## Integration Points
- Sits between `cmGeneratorTarget` metadata and concrete generator back ends.
- Designed explicitly for “Makefile and Ninja per-target generators,” so it is a shared infrastructure layer rather than a standalone component.

## Risks
- The base class stores raw pointers into generator infrastructure; object lifetime is externally managed.
- Because several helpers return strings by value from cached maps, derived classes must use them consistently to avoid unnecessary recomputation or mismatched config/language lookups.
- `UseLWYU` exists as shared state but is not self-documenting in the header; derived classes must coordinate its semantics.

## Test/Build Signals
- Interface tests for derived generators should confirm that overriding only the pure virtual hooks is sufficient to obtain correct shared behavior.
- Build stability depends on this header remaining synchronized with the implementation and concrete generator subclasses.
