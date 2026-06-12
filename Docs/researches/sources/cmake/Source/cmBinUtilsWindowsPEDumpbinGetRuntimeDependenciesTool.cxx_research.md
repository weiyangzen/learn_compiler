# Research: sources/cmake/Source/cmBinUtilsWindowsPEDumpbinGetRuntimeDependenciesTool.cxx

## Purpose
Implements Windows PE dependency extraction by parsing `dumpbin` output. It turns the textual import list into a vector of DLL names.

## Important APIs/Data Structures
- Exposes or references `cmBinUtilsWindowsPEDumpbinGetRuntimeDependenciesTool::GetFileInfo`.
- Depends on `cmRuntimeDependencyArchive.h` for core behavior.

## Control Flow
The implementation launches `dumpbin` via libuv helpers, streams stdout, and applies a regular expression to lines in the import table section. Matching lines are appended to the `needed` output vector.

## Dependencies
- Includes `cmBinUtilsWindowsPEDumpbinGetRuntimeDependenciesTool.h`.
- Includes `sstream`.
- Includes `vector`.
- Includes `cmsys/RegularExpression.hxx`.
- Includes `cmRuntimeDependencyArchive.h`.
- Includes `cmUVProcessChain.h`.
- Includes `cmUVStream.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsWindowsPEDumpbinGetRuntimeDependenciesTool.h` is the closest local implementation/declaration partner.

## Risks
The parser assumes a recognizable `dumpbin` output layout. Changes in Visual Studio tooling, localization, or environment setup can prevent the import list from being detected.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsWindowsPEDumpbinGetRuntimeDependenciesTool.cxx` with about 71 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
