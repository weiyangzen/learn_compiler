# Research: sources/cmake/Source/CPack/cmCPackGenerator.cxx

## Purpose
This file implements the shared CPack packaging pipeline. It is the core orchestration layer that initializes generator options, stages installs, discovers files/components, delegates format-specific package creation, and copies final artifacts to the requested output directory.

## Important APIs/Data Structures
- `DoPackage()` is the top-level workflow used by concrete generators.
- Install helpers split staging into `InstallProjectViaInstallCommands`, `InstallProjectViaInstallScript`, `InstallProjectViaInstalledDirectories`, and `InstallProjectViaInstallCMakeProjects`.
- `InstallCMakeProject()` is the heaviest shared routine; it drives `cmake_install.cmake`, component subdirectories, `DESTDIR`, absolute-destination tracking, and component file discovery.
- Option helpers `SetOption`, `SetOptionIfNotSet`, `GetOption`, `IsOn`, and `GetOptionIfSet` turn the associated `cmMakefile` into the generator's mutable option store.
- State mutated here includes `packageFileNames`, `files`, `toplevel`, `CMakeProjects`, `Components`, `ComponentGroups`, and `InstallationTypes`.

## Control Flow
- `Initialize()` binds the generator to a `cmMakefile`, loads an optional project config file, calls `InitializeInternal()`, and reconciles temporary directory variables.
- `PrepareNames()` validates mandatory options, derives all staging/output paths, loads package descriptions, and validates checksum algorithms.
- `InstallProject()` clears the temp tree, sets up `DESTDIR`, parses default directory permissions, then runs the four installation pathways plus optional pre-build scripts.
- `DoPackage()` prepares grouping, removes the top-level tree if requested, performs staging, globs the final staging tree, seeds `packageFileNames`, calls virtual `PackageFiles()`, then runs post-build scripts, copies final outputs, and generates checksums.
- `PrepareGroupingKind()` resolves the component packaging mode from multiple `CPACK_COMPONENTS_*` knobs and the fallback grouping string.

## Dependencies
- Strongly coupled to core CMake infrastructure: `cmMakefile`, `cmGlobalGenerator`, `cmState`, `cmake`, `cmVersion`, and installed-file metadata.
- Uses `cmsys::Glob` and `cmsys::RegularExpression` for file discovery and ignore rules.
- Uses `cmGeneratedFileStream`, `cmCryptoHash`, `cmFileTimes`, `cmFSPermissions`, `cmWorkingDirectory`, and `cmSystemTools` for IO, hashing, timestamp propagation, permissions, cwd changes, and subprocess execution.

## Integration Points
- All concrete generators depend on this file's lifecycle and usually only override `InitializeInternal()`, `PackageFiles()`, and a few policy hooks.
- Internal modules and scripts are integrated through `ReadListFile`, install scripts, pre/post build scripts, and `CPACK_INSTALL_CMAKE_PROJECTS`.
- Component and group metadata are lazily synthesized from `CPACK_COMPONENT_*`, `CPACK_COMPONENT_GROUP_*`, and `CPACK_INSTALL_TYPE_*` variables here, making this the canonical bridge from option space to in-memory component graphs.

## Risks
- The staging pipeline is highly stateful; many helpers rewrite environment variables, mutable options, and component file lists in place.
- `GetOption()` logs null accesses only at debug level, so missing-option bugs can propagate a long way before causing visible failures.
- `InstallCMakeProject()` combines staging layout, component diffing, absolute-destination handling, and custom variable injection, so regressions there affect nearly every binary-package generator.
- Compatibility code around `CPACK_TEMPORARY_DIRECTORY` and `CPACK_TEMPORARY_INSTALL_DIRECTORY` preserves legacy behavior but increases configuration ambiguity.

## Test/Build Signals
- This file is the main build signal for CPack integration with core CMake APIs; interface drift in `cmMakefile`, `cmGlobalGenerator`, or install scripts surfaces here quickly.
- Runtime logs and side effects are rich: `InstallOutput.log`, `PreinstallOutput.log`, temporary staging directories, copied package files, and checksum outputs.
- Validation covers missing mandatory options, invalid checksum algorithms, bad permission strings, malformed install-project lists, unsupported absolute destinations, and failed post-build scripts.
