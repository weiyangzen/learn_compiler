# Research: sources/cmake/Source/cmGlobalCommonGenerator.h

## Purpose
Declares shared infrastructure for global generators that have similar notions of directory-level targets, an `edit_cache` target, and clang-tidy export-fixes cleanup.

## Important APIs/data structures
- `cmGlobalCommonGenerator : public cmGlobalGenerator`
- `struct DirectoryTarget`
  - `cmLocalGenerator* LG`
  - nested `Target` with `cmGeneratorTarget const* GT` and `ExcludedFromAllInConfigs`
  - nested `Dir` with `Path` and `ExcludeFromAll`
- Public helpers:
  - `ComputeDirectoryTargets()`
  - `IsExcludedFromAllInConfig(...)`
  - `AddClangTidyExportFixesDir(...)`
  - `AddClangTidyExportFixesFile(...)`
- Protected hooks:
  - `SupportsDirectConsole()`
  - `GetEditCacheTargetName()`
  - `GetEditCacheCommand()`
  - `RemoveUnknownClangTidyExportFixesFiles()`

## Control flow
The header establishes a small shared-state model: generators collect known clang-tidy directories/files during generation, then call cleanup afterward. It also formalizes a reusable directory-target computation contract that concrete generators can use when writing aggregated build rules.

## Dependencies
- Base `cmGlobalGenerator`.
- Standard `map`, `set`, `string`, and `vector` containers.
- Forward declarations for `cmake`, `cmGeneratorTarget`, and `cmLocalGenerator`.

## Integration points
Concrete backends like FASTBuild or Make/Ninja variants inherit this class to reuse directory-target logic and the `edit_cache` target name/command behavior. The clang-tidy tracking sets are part of that shared contract.

## Risks
- The class stores raw pointers inside `DirectoryTarget`, so consumers must treat the returned map as generation-pass data rather than long-lived ownership.
- Shared utility classes can accumulate unrelated responsibilities over time; this header already spans directory aggregation, cache editing, and file cleanup concerns.

## Test/build signals
Build signals are interface compatibility with derived generators. Functional signals show up when derived generators correctly expose `edit_cache`, compute directory-level dependencies, and clean stale clang-tidy outputs.
