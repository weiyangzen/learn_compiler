# Research: sources/cmake/Source/CPack/IFW/cmCPackIFWGenerator.h

## Purpose
Declares the QtIFW CPack generator class and its persistent packaging state.

## Important APIs/Data Structures
- Publicly exposes the `cmCPackGenerator` overrides that matter for IFW: `InitializeInternal()`, `PackageFiles()`, `GetPackagingInstallPrefix()`, component/group lookup, and component-install suffix helpers.
- Defines `PackagesMap`, `RepositoriesMap`, and `DependenceMap`.
- Stores `Installer`, `Repository`, package/repository caches, dependency maps, tool paths, framework version, archive settings, and additional package/repository directories.

## Control Flow
The header shows that initialization, package orchestration, repository lookup, and command construction are split between protected overrides and private helpers. Friend declarations indicate tight coupling with installer/package/repository helper types.

## Dependencies
Inherits from both `cmCPackGenerator` and `cmCPackIFWCommon`. Forward-declares `cmCPackComponent` and `cmCPackComponentGroup`, and includes all IFW helper headers because the class embeds those helper objects by value.

## Integration Points
Acts as the coordination point for IFW component packaging, repository generation, and command invocation. Its maps connect generic CPack component/group objects to IFW package objects consumed by `cmCPackIFWInstaller`.

## Risks
Because helpers are stored by value and made `friend`, internal invariants are shared across files instead of being encapsulated. Package naming and dependency maps are central mutable state; if they drift from the base generator’s component map, later shell-out phases can package the wrong metadata.

## Test/Build Signals
This header is a structural build signal for the IFW generator family. Changes here would force rebuilds across all IFW translation units and likely require integration testing rather than isolated unit tests.
