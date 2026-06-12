# Research: sources/cmake/Source/cmBinUtilsMacOSMachOGetRuntimeDependenciesTool.cxx

## Purpose
Provides the small shared base for Mach-O dependency extractors. It exists mainly to carry the archive pointer and common error reporting path.

## Important APIs/Data Structures
- Exposes or references `cmBinUtilsMacOSMachOGetRuntimeDependenciesTool::SetError`.
- Depends on `cmRuntimeDependencyArchive.h` for core behavior.

## Control Flow
Runtime flow is trivial: construction stores the archive and `SetError` delegates error text. Parsing behavior is entirely in the concrete `otool` reader.

## Dependencies
- Includes `cmBinUtilsMacOSMachOGetRuntimeDependenciesTool.h`.
- Includes `cmRuntimeDependencyArchive.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsMacOSMachOGetRuntimeDependenciesTool.h` is the closest local implementation/declaration partner.

## Risks
Low local risk, but it is part of the common contract between Mach-O tool wrappers and the archive-driven resolver.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsMacOSMachOGetRuntimeDependenciesTool.cxx` with about 20 source lines. Contains platform-specific behavior beyond a single generic code path.
