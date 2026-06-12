# Research: sources/cmake/Source/CPack/IFW/cmCPackIFWInstaller.h

## Purpose
Declares the installer-level IFW metadata container and generation interface.

## Important APIs/Data Structures
- Large field set mirrors IFW `config.xml` elements: naming, branding, wizard layout, target directories, control scripts, resources, product images, and run-program settings.
- `PackagesMap` tracks package metadata objects by IFW package name.
- `RepositoriesVector` tracks remote repositories to embed in installer config.
- Main methods are `ConfigureFromOptions()`, `GenerateInstallerFile()`, and `GeneratePackageFiles()`.

## Control Flow
The class is primarily a data holder populated by `ConfigureFromOptions()`, then consumed by XML-generation methods. `Directory` is the staging root shared with package generation.

## Dependencies
Inherits from `cmCPackIFWCommon`; forward-declares package/repository helper types. macOS-only signing identity storage is conditionally compiled.

## Integration Points
This type sits between the top-level generator and per-package metadata writers. The generator assigns `Generator`, `Directory`, `Packages`, and `RemoteRepositories`, then calls its generation methods.

## Risks
The class has many string fields with implicit contracts to IFW XML semantics. Because validation is deferred to implementation, header-level changes can easily widen or narrow accepted option sets without obvious compiler feedback.

## Test/Build Signals
Changes here affect installer config generation and any code that constructs IFW installers. Build coverage is compile-time only; runtime correctness depends on integration tests that inspect generated IFW staging output.
