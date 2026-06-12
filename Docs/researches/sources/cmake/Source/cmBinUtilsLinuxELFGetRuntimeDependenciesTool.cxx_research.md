# Research: sources/cmake/Source/cmBinUtilsLinuxELFGetRuntimeDependenciesTool.cxx

## Purpose
Implements the small shared base for Linux ELF metadata extractors. Its main job is to retain the archive pointer and route error text back to the archive.

## Important APIs/Data Structures
- Exposes or references `cmBinUtilsLinuxELFGetRuntimeDependenciesTool::SetError`.
- Depends on `cmRuntimeDependencyArchive.h` for core behavior.

## Control Flow
The file has almost no branching: the constructor stores the archive reference and `SetError` forwards an error string. Actual ELF parsing is delegated to concrete subclasses such as the objdump-based implementation.

## Dependencies
- Includes `cmBinUtilsLinuxELFGetRuntimeDependenciesTool.h`.
- Includes `cmRuntimeDependencyArchive.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsLinuxELFGetRuntimeDependenciesTool.h` is the closest local implementation/declaration partner.

## Risks
The file itself is low risk, but its contract is central to error propagation from external-tool parsers into the runtime dependency archive.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsLinuxELFGetRuntimeDependenciesTool.cxx` with about 20 source lines. Contains platform-specific behavior beyond a single generic code path.
