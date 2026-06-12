# Research: sources/cmake/Source/CPack/cmCPackRPMGenerator.h

## Purpose
Declares the RPM generator interface and documents the design intent: keep the C++ layer small and push most RPM-specific work into CMake macro files.

## Important APIs/Data Structures
- Inherits from `cmCPackGenerator`.
- Static `CanGenerate()` checks `rpmbuild` availability on macOS and otherwise preserves legacy permissive behavior.
- Overrides `InitializeInternal()`, `PackageFiles()`, `GetOutputExtension()`, `GetSanitizedDirOrFileName()`, `SupportsComponentInstallation()`, `GetComponentInstallSuffix()`, and `GetComponentInstallDirNameSuffix()`.
- Declares helper methods `PackageOnePack`, `PackageComponents`, `PackageComponentsAllInOne`, and `AddGeneratedPackageNames()`.

## Control Flow
The header exposes a staged packaging model: initialize defaults, choose between monolithic and component paths, optionally split into multiple logical packs, and use helper methods to prepare each pack. The comments highlight that component-install handling is a first-class concern.

## Dependencies
- Base generator infrastructure plus `cmSystemTools` use inside `CanGenerate()`.
- No extra state members; behavior is driven by inherited option maps and component metadata.

## Integration Points
- Registered as a standard CPack generator and queried for capability through `CanGenerate()` and `SupportsComponentInstallation()`.
- The interface is shaped around cooperation with `CPackRPM.cmake` and shared component packaging logic in the base class.

## Risks
- The split between C++ orchestration and script implementation makes interface stability important.
- Platform-specific `CanGenerate()` behavior differs on macOS versus other systems, so generator availability can vary unexpectedly across environments.
- The component suffix overrides affect staging layout and therefore every component-based RPM build.

## Test/Build Signals
Header-level validation should include generator registration, output extension `.rpm`, and correct capability reporting. Runtime tests should verify `CanGenerate()` on macOS, component suffix mapping, and compatibility with the RPM script layer.
