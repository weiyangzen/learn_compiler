# Research: sources/cmake/Source/CPack/IFW/cmCPackIFWGenerator.cxx

## Purpose
Implements the Qt Installer Framework top-level CPack generator. This file turns resolved CPack state into IFW staging content, then invokes QtIFW tools (`repogen`, `binarycreator`) to emit repositories and the final installer artifact.

## Important APIs/Data Structures
- `cmCPackIFWGenerator::PackageFiles()` is the main entry point.
- `BuildRepogenCommand()` and `BuildBinaryCreatorCommand()` assemble version-sensitive command lines.
- `RunRepogen()` and `RunBinaryCreator()` execute external tools and persist failure logs to `IFWOutput.log`.
- `InitializeInternal()` resolves tool paths, framework version, archive settings, and repository/package options.
- Package/repository state is stored in `Packages`, `Repositories`, `BinaryPackages`, `DownloadedPackages`, `DependentPackages`, `ComponentPackages`, and `GroupPackages`.

## Control Flow
`PackageFiles()` first asks `Installer` to generate `config/config.xml` and package metadata, then optionally runs `repogen`, then runs `binarycreator`. `InitializeInternal()` lazily loads `CPackIFW.cmake` when key tool variables are missing, configures installer/repository helpers, computes executable/output suffixes, and validates required tools. Component/group lookup overrides create `cmCPackIFWPackage` objects on demand and cache them before packaging.

## Dependencies
Depends on `cmCPackGenerator` for generic component discovery and staging behavior, `cmCPackIFWInstaller`/`cmCPackIFWPackage`/`cmCPackIFWRepository` for IFW-specific XML generation, and `cmSystemTools` for command execution. Version checks come from `cmCPackIFWCommon`.

## Integration Points
Consumes many `CPACK_IFW_*` and fallback `CPACK_*` options, especially tool paths, archive settings, package naming, repository lists, and download policy. Produces staging content under the generator `toplevel`, repository output under `repository/`, and installer output as the first `packageFileNames` entry.

## Risks
Behavior changes substantially with QtIFW version gates; unsupported options are silently downgraded to warnings in several paths. Name resolution for grouped components can collapse packages together depending on `componentPackageMethod` and `CPACK_IFW_RESOLVE_DUPLICATE_NAMES`. External tool failures are only surfaced after shell-out, so misconfiguration is late and environment-sensitive.

## Test/Build Signals
Build-only signals are strong: many compile-time includes and cross-file collaborators. Runtime confidence depends on availability of `binarycreator` and optionally `repogen`; failures are logged via `IFWOutput.log`. No unit-test hooks appear here, so coverage likely comes from end-to-end CPack generator tests.
