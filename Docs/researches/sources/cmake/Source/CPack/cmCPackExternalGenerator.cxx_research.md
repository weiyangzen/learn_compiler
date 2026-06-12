# Research: sources/cmake/Source/CPack/cmCPackExternalGenerator.cxx

## Purpose
This implementation exposes CPack state to external packaging tools by writing a structured JSON description and optionally delegating final artifact creation to a user-provided CMake script.

## Important APIs/Data Structures
- `cmCPackExternalGenerator` overrides initialization, package emission, component support, and every staging/install hook from the base class.
- `cmCPackExternalVersionGenerator` and `cmCPackExternalVersion1Generator` encapsulate output format versioning and JSON schema evolution.
- JSON is built with `Json::Value` plus `Json::StreamWriterBuilder`.

## Control Flow
- `InitializeInternal` seeds `CPACK_EXTERNAL_KNOWN_VERSIONS`, runs `Internal/CPack/CPackExternal.cmake`, and selects a versioned JSON writer based on `CPACK_EXTERNAL_SELECTED_MAJOR`.
- `PackageFiles` writes `package.json` or the first provisional package filename, then optionally executes `CPACK_EXTERNAL_PACKAGE_SCRIPT`.
- If the external package script sets `CPACK_EXTERNAL_BUILT_PACKAGES`, those paths replace the base class `packageFileNames`.
- The install/staging hooks (`InstallProjectViaInstallCommands`, `InstallProjectViaInstallScript`, `InstallProjectViaInstalledDirectories`, `RunPreinstallTarget`, `InstallCMakeProject`) all short-circuit when staging is disabled.

## Dependencies
- Depends on `Internal/CPack/CPackExternal.cmake` to negotiate the selected output format version.
- Uses JsonCpp wrappers (`cm3p/json`) for serialization.
- Uses `cmMakefile`, `cmGeneratedFileStream`, `cmList`, and `cmSystemTools` for script execution and option expansion.

## Integration Points
- Integrates tightly with the base class by selectively disabling its staging/install behavior through `StagingEnabled()`.
- The JSON writer pulls standard package metadata from the same `CPACK_*` options consumed by other generators, making this a structured handoff rather than a separate configuration model.
- External scripts can fully replace generated package paths by setting `CPACK_EXTERNAL_BUILT_PACKAGES`.

## Risks
- `PackageFiles` assumes `this->Generator` was initialized; if `CPACK_EXTERNAL_SELECTED_MAJOR` is unexpected, later dereference risk depends on script behavior.
- The package script must be an absolute path or the run fails immediately.
- Disabling staging changes the semantics of every inherited install hook, so external consumers must understand whether they are receiving a staged tree or only metadata.

## Test/Build Signals
- Build-time signals include JsonCpp availability and the internal module script.
- Runtime output is inspectable as JSON, making schema regressions easier to detect than binary package regressions.
- Error paths are explicit for module-script failures, non-absolute package script paths, and downstream CMake script execution failures.
