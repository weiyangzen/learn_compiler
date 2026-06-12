# Research: sources/cmake/Source/CPack/IFW/cmCPackIFWPackage.cxx

## Purpose
Implements IFW package metadata construction for root packages, component packages, and component-group packages, then writes `meta/package.xml`.

## Important APIs/Data Structures
- `CompareStruct` and `DependenceStruct` parse and render IFW dependency/version syntax.
- `ConfigureFromOptions()`, `ConfigureFromComponent()`, `ConfigureFromGroup()`, and `ConfigureFromPrefix()` layer defaults with component/group-specific overrides.
- `GeneratePackageFile()` writes translated display/description text, dependencies, copied scripts/UI/translations/licenses, and behavioral flags.
- Dependency state is split between resolved `Dependencies` and unresolved/shared `AlienDependencies` / `AlienAutoDependOn`.

## Control Flow
Each configuration path starts with `DefaultConfiguration()`, fills basic naming/version fields, derives component/group properties, then calls `ConfigureFromPrefix()` for shared override handling. `ConfigureFromPrefix()` consumes multilingual text, release metadata, dependencies, replacement behavior, privilege flags, and visibility/default rules. `GeneratePackageFile()` finalizes file copies and emits IFW XML in package order.

## Dependencies
Relies on generic component/group models from `cmCPackComponentGroup.h`, option/version helpers from `cmCPackIFWCommon`, and generator caches for dependency/package name resolution. Uses `cmXMLWriter`, `cmTimestamp`, and filesystem helpers.

## Integration Points
Packages are created on demand by `cmCPackIFWGenerator`, linked back to `Installer`, and then serialized by either `GeneratePackageFiles()` or the root package path. Dependency rendering is sensitive to the generator’s discovered framework version.

## Risks
Dependency syntax is subtle: hyphen and colon separators behave differently across QtIFW versions, and hyphens in package names require 3.1+. Package identity can shift depending on group/common-package policy. License and UI lists expect paired/list formats; malformed values degrade to warnings and dropped metadata.

## Test/Build Signals
Good build-time signals exist through strongly typed collaborators, but semantic correctness is mostly visible only in generated `package.xml` files and successful installer behavior. Version-specific dependency cases are especially likely to need integration tests.
