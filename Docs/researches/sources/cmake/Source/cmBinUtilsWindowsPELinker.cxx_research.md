# Research: sources/cmake/Source/cmBinUtilsWindowsPELinker.cxx

## Purpose
Implements Windows runtime dependency scanning for PE binaries. It chooses an extraction tool, resolves DLLs through origin/system/search directories, normalizes casing, and recursively scans discovered shared libraries.

## Important APIs/Data Structures
- Exposes or references `cmBinUtilsWindowsPELinker::cmBinUtilsWindowsPELinker`.
- Exposes or references `cmBinUtilsWindowsPELinker::Prepare`.
- Exposes or references `cmBinUtilsWindowsPELinker::ScanDependencies`.
- Exposes or references `cmSystemTools::LowerCase`.
- Exposes or references `cmSystemTools::GetFilenamePath`.
- Exposes or references `cmBinUtilsWindowsPELinker::ResolveDependency`.

## Control Flow
Preparation auto-selects `dumpbin` when available and falls back to `objdump` otherwise. The scan path asks the tool for imported DLL names, lowercases them for matching, skips pre-excluded names, resolves each DLL via origin plus Windows/system search directories, restores on-disk casing when possible, adds resolved or unresolved results to the archive, and recursively scans unique resolved dependencies.

## Dependencies
- Includes `cmBinUtilsWindowsPELinker.h`.
- Includes `algorithm`.
- Includes `iterator`.
- Includes `sstream`.
- Includes `utility`.
- Includes `vector`.
- Includes `cm/memory`.
- Includes `cmBinUtilsWindowsPEDumpbinGetRuntimeDependenciesTool.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsWindowsPELinker.h` is the closest local implementation/declaration partner.

## Risks
DLL search order is security-sensitive and platform-specific, so path-resolution changes can materially alter results. Case normalization, tool availability, and recursive scanning of duplicate imports are the main correctness concerns.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsWindowsPELinker.cxx` with about 167 source lines. Contains Windows-specific compilation branches. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
