# Research: sources/cmake/Source/cmBinUtilsLinker.h

## Purpose
This header declares a runtime-dependency resolver that walks binaries and records resolved or unresolved paths in `cmRuntimeDependencyArchive`. It is an orchestration contract for the corresponding platform-specific implementation.

## Important APIs/Data Structures
- Exposes or references `cmRuntimeDependencyArchive`.
- Exposes or references `cmBinUtilsLinker`.
- Exposes or references `Prepare`.
- Exposes or references `ScanDependencies`.
- Exposes or references `SetError`.
- Exposes or references `NormalizePath`.

## Control Flow
There is no runtime control flow in this header; it exists to define declarations and types. Execution branches, validation, and state mutation happen in `sources/cmake/Source/cmBinUtilsLinker.cxx`.

## Dependencies
- Includes `string`.
- Includes `cmStateTypes.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsLinker.cxx` is the closest local implementation/declaration partner.

## Risks
The contract must remain consistent across platforms. Any signature drift or ownership ambiguity around output vectors, error propagation, or archive references would break runtime dependency scanning in subtle ways.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsLinker.h` with about 30 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code. Header-only surface with about 30 lines; it contributes via compilation rather than standalone execution. The presence of companion `sources/cmake/Source/cmBinUtilsLinker.cxx` is the main build signal that this declaration is exercised.
