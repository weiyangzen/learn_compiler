# Research: sources/cmake/Source/CPack/cmCPackProductBuildGenerator.h

## Purpose
Declares the `productbuild`-based macOS generator that extends the shared PKG distribution helper with concrete package-building and command-execution behavior.

## Important APIs/Data Structures
- Inherits from `cmCPackPKGGenerator`.
- Overrides `InitializeInternal()`, `PackageFiles()`, and `GetOutputExtension()`.
- Declares execution helpers `RunProductBuild()` and `GenerateComponentPackage()`.
- Declares `GetComponentScript()` to resolve component-scoped installer hook options.

## Control Flow
The header makes the orchestration split explicit: initialization locates tools, `PackageFiles()` drives the overall build, and `GenerateComponentPackage()` handles per-component leaf packages before the final distribution package is assembled.

## Dependencies
- Shared Apple package behavior from `cmCPackPKGGenerator`.
- `cmCPackComponent` metadata and `cmValue` option access.

## Integration Points
- Fits into the same CPack generator lifecycle as other backends while specializing the Apple `.pkg` output path.
- The protected API is designed to cooperate with resource/distribution helpers inherited from the PKG base class.

## Risks
- Because most behavior is external-tool orchestration, the interface surface is sensitive to command construction mistakes and option naming mismatches.
- Subclass-only helpers mean failures will usually appear at runtime during packaging rather than at compile time.

## Test/Build Signals
Compilation depends on the PKG base remaining stable. Runtime validation should confirm output extension `.pkg`, tool discovery, and correct selection of component installer scripts via `GetComponentScript()`.
