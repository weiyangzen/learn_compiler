# Research: sources/cmake/Source/cmBinUtilsMacOSMachOOToolGetRuntimeDependenciesTool.cxx

## Purpose
Implements Mach-O metadata extraction by parsing `otool` output. It returns both dependent libraries and embedded RPATH entries to the higher-level linker.

## Important APIs/Data Structures
- Exposes or references `cmBinUtilsMacOSMachOOToolGetRuntimeDependenciesTool::GetFileInfo`.
- Depends on `cmRuntimeDependencyArchive.h` for core behavior.

## Control Flow
The function spawns `otool` through the libuv process wrappers, reads stdout line-by-line, tracks whether it is inside an `LC_RPATH` command block or a load-command block, and uses regular expressions to capture `path` and `name` fields into output vectors.

## Dependencies
- Includes `cmBinUtilsMacOSMachOOToolGetRuntimeDependenciesTool.h`.
- Includes `sstream`.
- Includes `vector`.
- Includes `cmsys/RegularExpression.hxx`.
- Includes `cmRuntimeDependencyArchive.h`.
- Includes `cmUVProcessChain.h`.
- Includes `cmUVStream.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsMacOSMachOOToolGetRuntimeDependenciesTool.h` is the closest local implementation/declaration partner.

## Risks
Like other text parsers, it depends on the stability of external-tool formatting. Missing one pattern means the linker loses either a dependency edge or an RPATH needed for later resolution.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsMacOSMachOOToolGetRuntimeDependenciesTool.cxx` with about 103 source lines. Contains platform-specific behavior beyond a single generic code path.
