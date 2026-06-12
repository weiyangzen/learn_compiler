# Research: sources/cmake/Source/cmBinUtilsWindowsPELinker.h

## Purpose
This header declares a runtime-dependency resolver that walks binaries and records resolved or unresolved paths in `cmRuntimeDependencyArchive`. It is an orchestration contract for the corresponding platform-specific implementation.

## Important APIs/Data Structures
- Exposes or references `cmRuntimeDependencyArchive`.
- Exposes or references `cmBinUtilsWindowsPELinker`.
- Exposes or references `Prepare`.
- Exposes or references `ScanDependencies`.
- Exposes or references `ResolveDependency`.

## Control Flow
There is no runtime control flow in this header; it exists to define declarations and types. Execution branches, validation, and state mutation happen in `sources/cmake/Source/cmBinUtilsWindowsPELinker.cxx`.

## Dependencies
- Includes `memory`.
- Includes `string`.
- Includes `cmBinUtilsLinker.h`.
- Includes `cmBinUtilsWindowsPEGetRuntimeDependenciesTool.h`.
- Includes `cmStateTypes.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsWindowsPELinker.cxx` is the closest local implementation/declaration partner.

## Risks
The contract must remain consistent across platforms. Any signature drift or ownership ambiguity around output vectors, error propagation, or archive references would break runtime dependency scanning in subtle ways.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsWindowsPELinker.h` with about 31 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code. Header-only surface with about 31 lines; it contributes via compilation rather than standalone execution. The presence of companion `sources/cmake/Source/cmBinUtilsWindowsPELinker.cxx` is the main build signal that this declaration is exercised.
