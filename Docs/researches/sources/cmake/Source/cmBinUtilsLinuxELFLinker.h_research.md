# Research: sources/cmake/Source/cmBinUtilsLinuxELFLinker.h

## Purpose
This header declares a runtime-dependency resolver that walks binaries and records resolved or unresolved paths in `cmRuntimeDependencyArchive`. It is an orchestration contract for the corresponding platform-specific implementation.

## Important APIs/Data Structures
- Exposes or references `cmRuntimeDependencyArchive`.
- Exposes or references `cmBinUtilsLinuxELFLinker`.
- Exposes or references `Prepare`.
- Exposes or references `ScanDependencies`.
- Exposes or references `ResolveDependency`.
- Exposes or references `GetLDConfigPaths`.

## Control Flow
There is no runtime control flow in this header; it exists to define declarations and types. Execution branches, validation, and state mutation happen in `sources/cmake/Source/cmBinUtilsLinuxELFLinker.cxx`.

## Dependencies
- Includes `cmConfigure.h`.
- Includes `cstdint`.
- Includes `memory`.
- Includes `string`.
- Includes `vector`.
- Includes `cmBinUtilsLinker.h`.
- Includes `cmBinUtilsLinuxELFGetRuntimeDependenciesTool.h`.
- Includes `cmLDConfigTool.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsLinuxELFLinker.cxx` is the closest local implementation/declaration partner.

## Risks
The contract must remain consistent across platforms. Any signature drift or ownership ambiguity around output vectors, error propagation, or archive references would break runtime dependency scanning in subtle ways.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsLinuxELFLinker.h` with about 45 source lines. Contains platform-specific behavior beyond a single generic code path. Header-only surface with about 45 lines; it contributes via compilation rather than standalone execution. Includes `cmConfigure.h` to inherit the project's configuration macros. The presence of companion `sources/cmake/Source/cmBinUtilsLinuxELFLinker.cxx` is the main build signal that this declaration is exercised.
