# Research: sources/cmake/Source/cmInstallRuntimeDependencySet.cxx

## Purpose
Implements the runtime-dependency-set container that records seed artifacts and computes additional post-exclude files from target link-dependency closures.

## Important APIs/Data Structures
- The class stores vectors of `Item` subclasses for executables, libraries, and modules plus an optional `BundleExecutable`.
- `TargetItem` and `ImportedTargetItem` adapt `cmInstallTargetGenerator` and `cmInstallImportedRuntimeArtifactsGenerator` respectively to the common `Item` interface.
- `GetTargetDependsClosure` recursively memoizes linked non-cross executable/shared/module dependencies in `TargetDepends`.

## Control Flow
The add methods push unique pointers into the relevant vectors, and `AddBundleExecutable` also enforces the single-bundle invariant. `TargetItem::GetItemPath` and `ImportedTargetItem::GetItemPath` return config-specific artifact paths. `TargetItem::AddPostExcludeFiles` walks the cached dependency closure for the target and inserts each dependent artifact path into the strict post-exclude set used by runtime dependency harvesting.

## Dependencies
Depends on `cmGeneratorTarget`, `cmGlobalGenerator`, `cmInstallTargetGenerator`, `cmInstallImportedRuntimeArtifactsGenerator`, `cmTargetDepend`, and `cmStateTypes`.

## Integration Points
This type is the shared data model passed into `cmInstallGetRuntimeDependenciesGenerator` and dependency-set install generators. `cmInstallCommand.cxx` populates it during target and runtime-dependency install parsing.

## Risks
Recursive dependency-closure calculation is subtle and filtered by dependency type/link semantics, so changes in target-dependency representation can alter exclusion behavior. The single bundle-executable rule is enforced only by boolean return value, so callers must check it.

## Test/Build Signals
Important tests include multiple seed types, imported vs. non-imported items, closure expansion, and rejection of more than one bundle executable per set.
