# Research: sources/cmake/Source/cmBinUtilsMacOSMachOLinker.h

## Purpose
This header declares a runtime-dependency resolver that walks binaries and records resolved or unresolved paths in `cmRuntimeDependencyArchive`. It is an orchestration contract for the corresponding platform-specific implementation.

## Important APIs/Data Structures
- Exposes or references `cmRuntimeDependencyArchive`.
- Exposes or references `cmBinUtilsMacOSMachOLinker`.
- Exposes or references `Prepare`.
- Exposes or references `ScanDependencies`.
- Exposes or references `GetFileDependencies`.
- Exposes or references `ResolveDependency`.

## Control Flow
There is no runtime control flow in this header; it exists to define declarations and types. Execution branches, validation, and state mutation happen in `sources/cmake/Source/cmBinUtilsMacOSMachOLinker.cxx`.

## Dependencies
- Includes `memory`.
- Includes `string`.
- Includes `unordered_map`.
- Includes `vector`.
- Includes `cmBinUtilsLinker.h`.
- Includes `cmBinUtilsMacOSMachOGetRuntimeDependenciesTool.h`.
- Includes `cmStateTypes.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsMacOSMachOLinker.cxx` is the closest local implementation/declaration partner.

## Risks
The contract must remain consistent across platforms. Any signature drift or ownership ambiguity around output vectors, error propagation, or archive references would break runtime dependency scanning in subtle ways.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsMacOSMachOLinker.h` with about 69 source lines. Contains platform-specific behavior beyond a single generic code path. Header-only surface with about 69 lines; it contributes via compilation rather than standalone execution. The presence of companion `sources/cmake/Source/cmBinUtilsMacOSMachOLinker.cxx` is the main build signal that this declaration is exercised.
