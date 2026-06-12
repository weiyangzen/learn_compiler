# Research: sources/cmake/Source/cmCMakeMinimumRequired.cxx

## Purpose
Implements `cmake_minimum_required()` by parsing version bounds, comparing them against the running CMake version, storing the minimum version variable, and setting policy versions.

## Important APIs/Data Structures
- Primary entry point is `cmCMakeMinimumRequired`.
- Exposes or references `cmVersion::GetMajorVersion`.
- Exposes or references `cmVersion::GetMinorVersion`.
- Exposes or references `cmVersion::GetPatchVersion`.
- Exposes or references `cmVersion::GetTweakVersion`.
- Exposes or references `cmVersion::GetCMakeVersion`.

## Control Flow
The function scans arguments for `VERSION` and tolerated legacy `FATAL_ERROR`, splits a `<min>...<max>` range if present, parses numeric components with `sscanf`, compares them against `cmVersion` values, emits a fatal error when the running CMake is too old, and otherwise delegates unknown-argument enforcement to a helper that relaxes checks only when the declared max version is still in the future. Successful paths update `CMAKE_MINIMUM_REQUIRED_VERSION` and call `cmMakefile::SetPolicyVersion`.

## Dependencies
- Includes `cmCMakeMinimumRequired.h`.
- Includes `cstdio`.
- Includes `sstream`.
- Includes `cmDiagnostics.h`.
- Includes `cmExecutionStatus.h`.
- Includes `cmMakefile.h`.
- Includes `cmMessageType.h`.
- Includes `cmSystemTools.h`.

## Integration Points
Integrated with the surrounding CMake source layer through direct inclusion and calls from other Source translation units. The file primarily exchanges state through objects declared in the same Source subtree. The listed companion file `sources/cmake/Source/cmCMakeMinimumRequired.h` is the closest local implementation/declaration partner.

## Risks
Version parsing and future-version compatibility are both user-visible and policy-sensitive. Any change to how unknown arguments are tolerated across max-version ranges can break forward-compatibility strategies in projects.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmCMakeMinimumRequired.cxx` with about 167 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
