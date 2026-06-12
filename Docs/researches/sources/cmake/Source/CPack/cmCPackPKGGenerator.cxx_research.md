# Research: sources/cmake/Source/CPack/cmCPackPKGGenerator.cxx

## Purpose
Provides shared Apple PKG/distribution-package support used by higher-level macOS package generators. It handles resource-file preparation, distribution XML generation, component-choice modeling, dependency expressions, and install-domain/background metadata.

## Important APIs/Data Structures
- `InitializeInternal()` mostly defers to the base class after logging.
- `GetPackageName()` derives per-component `.pkg` filenames.
- `WriteDistributionFile()` builds `distribution.dist` from templates plus generated XML fragments.
- `CreateChoiceOutline()`, overloaded `CreateChoice()` methods, `CreateBackground()`, and `CreateDomains()` emit installer XML for groups, components, UI, and install scopes.
- `AddDependencyAttributes()` and `AddReverseDependencyAttributes()` recursively encode dependency relationships into `selected` expressions.
- `CopyCreateResourceFile()`, `CopyResourcePlistFile()`, and `CopyInstallScript()` materialize package resources and scripts.
- `PostFlightComponent` stores a synthetic component injected into choice generation when needed.

## Control Flow
The file's core flow centers on `WriteDistributionFile()`. It finds the XML template, emits installer-wide options and domains, generates a `choices-outline` tree from groups/components, emits corresponding `choice` nodes, optionally adds a postflight component and theme-specific backgrounds, stores compatibility variables such as `CPACK_PACKAGEMAKER_CHOICES`, and configures the final `distribution.dist`.

Component choice generation calculates package identifiers, visibility/selection defaults, dependency-driven JavaScript expressions, package references, and install size metadata. Resource helpers validate configured files, enforce Apple-supported extensions, set companion option values, and copy/configure files into staging locations.

## Dependencies
- CPack base generator and component/group models.
- XML emission through `cmXMLWriter`.
- Filesystem/string helpers from `cmSystemTools`, `cmStringAlgorithms`, and `cmValue`.
- CPack template files such as `CPack.distribution.dist.in` and plist templates.

## Integration Points
- Shared superclass for Apple-specific generators, especially `cmCPackProductBuildGenerator`.
- Consumes CPack options like `CPACK_PRODUCTBUILD_IDENTIFIER`, `CPACK_PRODUCTBUILD_DOMAINS*`, `CPACK_RESOURCE_FILE_*`, `CPACK_DOWNLOAD_SITE`, and package version/vendor/name.
- Produces the `distribution.dist` payload and compatibility variables expected by historical PackageMaker-era templates.

## Risks
- XML output is built from many string-level option lookups; invalid option combinations can produce syntactically valid but semantically wrong installer behavior.
- Dependency expression generation is recursive and assumes component graph integrity.
- Resource copying is strict about extensions and file existence, so misconfiguration surfaces late during packaging.
- Backward-compatibility variables increase maintenance burden because old and new template contracts coexist.

## Test/Build Signals
Key signals are successful generation of `distribution.dist`, correct `choice` trees for grouped and orphan components, valid resource-file copying, and proper dependency-driven selection behavior in the macOS installer UI. Apple installer smoke tests and component-download/install-size checks are especially relevant.
