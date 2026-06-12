# Research: sources/cmake/Source/cmBinUtilsMacOSMachOLinker.cxx

## Purpose
Implements macOS runtime dependency scanning for Mach-O binaries, including `@rpath`, `@loader_path`, and `@executable_path` resolution. It recursively records reachable dylibs in the runtime dependency archive.

## Important APIs/Data Structures
- Exposes or references `cmSystemTools::PathExists`.
- Exposes or references `cmBinUtilsMacOSMachOLinker::cmBinUtilsMacOSMachOLinker`.
- Exposes or references `cmBinUtilsMacOSMachOLinker::Prepare`.
- Exposes or references `cmBinUtilsMacOSMachOLinker::GetFileInfo`.
- Exposes or references `cmBinUtilsMacOSMachOLinker::ScanDependencies`.
- Exposes or references `cmSystemTools::GetFilenamePath`.

## Control Flow
Preparation selects the extractor tool, `GetFileInfo` memoizes parsed dependency/rpath results to reduce repeated `otool` calls, and the scan path chooses an executable-origin context before resolving each dependency. Resolution branches on the install-name prefix, normalizes absolute paths, filters expected missing system-cache dylibs, adds resolved paths to the archive, and recursively scans newly discovered libraries while carrying parent RPATH context.

## Dependencies
- Includes `cmBinUtilsMacOSMachOLinker.h`.
- Includes `sstream`.
- Includes `string`.
- Includes `utility`.
- Includes `vector`.
- Includes `cm/memory`.
- Includes `cmBinUtilsMacOSMachOOToolGetRuntimeDependenciesTool.h`.
- Includes `cmRuntimeDependencyArchive.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsMacOSMachOLinker.h` is the closest local implementation/declaration partner.

## Risks
Mach-O install-name semantics are tricky and path order matters. Wrong handling of nested RPATHs or executable/loader-relative paths can produce false unresolved results or resolve the wrong dylib copy.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsMacOSMachOLinker.cxx` with about 285 source lines. Contains platform-specific behavior beyond a single generic code path.
