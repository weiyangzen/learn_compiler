# Research: sources/cmake/Source/cmBinUtilsWindowsPEObjdumpGetRuntimeDependenciesTool.cxx

## Purpose
Implements Windows PE dependency extraction by parsing `objdump` output. It is the fallback when `dumpbin` is unavailable.

## Important APIs/Data Structures
- Exposes or references `cmBinUtilsWindowsPEObjdumpGetRuntimeDependenciesTool::GetFileInfo`.
- Exposes or references `cmSystemTools::GetLineFromStream`.
- Depends on `cmRuntimeDependencyArchive.h` for core behavior.
- Depends on `cmSystemTools.h` for core behavior.

## Control Flow
The function launches `objdump` through the process-chain wrappers, reads stdout, and applies a regular expression to import lines to populate the `needed` DLL list.

## Dependencies
- Includes `cmBinUtilsWindowsPEObjdumpGetRuntimeDependenciesTool.h`.
- Includes `sstream`.
- Includes `vector`.
- Includes `cmsys/RegularExpression.hxx`.
- Includes `cmRuntimeDependencyArchive.h`.
- Includes `cmSystemTools.h`.
- Includes `cmUVProcessChain.h`.
- Includes `cmUVStream.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsWindowsPEObjdumpGetRuntimeDependenciesTool.h` is the closest local implementation/declaration partner.

## Risks
As with the dumpbin parser, correctness depends on external textual output. The fallback nature of this path means it may be exercised in toolchains that are already less standardized.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsWindowsPEObjdumpGetRuntimeDependenciesTool.cxx` with about 72 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
