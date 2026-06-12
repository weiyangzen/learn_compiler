# Research: sources/cmake/Source/cmFindPackageCommand.h

## Purpose
Declares the `cmFindPackageCommand` class, which specializes `cmFindCommon` for CMake's package discovery workflow across module files, config packages, and CPS package descriptions.

## Important APIs/Data Structures
- Public API consists of the constructor, destructor, `InitialPass`, and static `Sort`.
- Search behavior is parameterized by enums `SortOrderType`, `SortDirectionType`, `PackageDescriptionType`, `HandlePackageModeType`, `FoundPackageMode`, `RequiredStatus`, `SearchResult`, and `FindState`.
- Path classification is extended with nested `PathLabel` constants for package redirects and registries.
- Package metadata structures include `Appendix`, `AppendixMap`, `OriginalDef`, `ConsideredPath`, `ConfigName`, and `ConfigFileInfo`.
- Persistent state includes version fields, mode flags, component sets, search-prefix controls, considered-path vectors, and CPS readers/import data.

## Control Flow
- The header sketches a multi-stage pipeline: parse/initialization via `InitialPass`, mode dispatch via `FindPackage*`, path expansion via `ComputePrefixes` and `FillPrefixes*`, file selection via `SearchDirectory`/`FindConfigFile`, then version/dependency import via `CheckVersion`, `FindPackageDependencies`, and `ImportPackageTargets`.
- Temporary state management is explicitly designed with `InheritOptions`, `AddFindDefinition`, `RestoreFindDefinitions`, and push/pop helpers for package root stacks.
- Result publication is centralized in `AppendSuccessInformation`, `AppendToFoundProperty`, `StoreVersionFound`, and cache-variable helpers.

## Dependencies
- Inherits from `cmFindCommon`.
- References `cmExecutionStatus`, `cmPackageState`, `cmSearchPath`, `cmPackageInformation`, `cmPackageInfoReader`, and policy support types.
- Uses STL maps, sets, vectors, unique/shared pointers, and `cm::string_view`.

## Integration Points
- The class is the implementation object behind `bool cmFindPackage(...)`.
- Exposes friend access for `std::hash<ConfigFileInfo>` and `cmFindPackageDebugState`, showing that debug/reporting code reads deep internal search state.
- Bridges `find_package()` policy, cache, provider, and package-metadata systems through its stored members and helper declarations.

## Risks
- The class has a very large mutable surface, so adding new options or search sources can introduce ordering bugs or stale state reuse across recursive calls.
- Many members represent coupled invariants, especially version fields and search-mode flags; breaking those invariants would cause misleading `_FOUND` or version results.
- Debug/reporting friends depend on internal layout, which raises maintenance cost when refactoring.

## Test/Build Signals
- Header-level signals include explicit policy awareness, registry-view support, CPS support, and template hashing hooks.
- Build breakage is likely if related forward declarations drift from the implementation or if enum/member additions are not reflected in debug or hashing code.
- Good coverage should assert default member behavior, sort semantics, and correct mode flag combinations once driven by `InitialPass`.
