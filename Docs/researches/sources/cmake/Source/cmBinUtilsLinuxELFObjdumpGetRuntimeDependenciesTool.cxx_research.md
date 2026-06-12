# Research: sources/cmake/Source/cmBinUtilsLinuxELFObjdumpGetRuntimeDependenciesTool.cxx

## Purpose
Implements Linux ELF metadata extraction by parsing `objdump` output. It fills lists of needed libraries, RPATHs, and RUNPATHs for the higher-level linker.

## Important APIs/Data Structures
- Exposes or references `cmBinUtilsLinuxELFObjdumpGetRuntimeDependenciesTool::GetFileInfo`.
- Exposes or references `cmSystemTools::SplitString`.
- Depends on `cmRuntimeDependencyArchive.h` for core behavior.
- Depends on `cmSystemTools.h` for core behavior.

## Control Flow
The implementation launches `objdump` through the libuv process helpers, streams stdout, and matches lines with regular expressions to extract dependency and path records. The control flow is an external-process wrapper plus a parse loop that appends recognized fields into output vectors.

## Dependencies
- Includes `cmBinUtilsLinuxELFObjdumpGetRuntimeDependenciesTool.h`.
- Includes `sstream`.
- Includes `vector`.
- Includes `cmsys/RegularExpression.hxx`.
- Includes `cmRuntimeDependencyArchive.h`.
- Includes `cmSystemTools.h`.
- Includes `cmUVProcessChain.h`.
- Includes `cmUVStream.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsLinuxELFObjdumpGetRuntimeDependenciesTool.h` is the closest local implementation/declaration partner.

## Risks
The parser is coupled to the exact textual format of `objdump` output. Tool-version drift, localization, or unexpected binary metadata formatting can cause silent omissions.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsLinuxELFObjdumpGetRuntimeDependenciesTool.cxx` with about 88 source lines. Contains platform-specific behavior beyond a single generic code path.
