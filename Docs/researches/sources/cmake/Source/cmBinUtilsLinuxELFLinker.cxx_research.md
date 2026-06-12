# Research: sources/cmake/Source/cmBinUtilsLinuxELFLinker.cxx

## Purpose
Implements Linux runtime dependency scanning for ELF binaries. It combines external-tool metadata extraction, ldconfig search paths, RPATH/RUNPATH rules, architecture filtering, and recursive dependency traversal.

## Important APIs/Data Structures
- Exposes or references `cmBinUtilsLinuxELFLinker::cmBinUtilsLinuxELFLinker`.
- Exposes or references `cmBinUtilsLinuxELFLinker::Prepare`.
- Exposes or references `cmBinUtilsLinuxELFLinker::ScanDependencies`.
- Exposes or references `cmSystemTools::GetFilenamePath`.
- Exposes or references `cmBinUtilsLinuxELFLinker::ResolveDependency`.
- Exposes or references `cmSystemTools::PathExists`.

## Control Flow
Preparation chooses an extractor tool and an `ldconfig` reader based on makefile settings. The scan path first verifies ELF architecture with `cmELF`, then performs a breadth-first walk: read needed libraries plus RPATH/RUNPATH, expand `$ORIGIN` tokens, compose search paths, resolve each dependency, add resolved or unresolved entries to `cmRuntimeDependencyArchive`, and queue unique resolved libraries for further scanning. `ResolveDependency` first checks explicit search paths and then project-provided fallback directories, emitting a warning when only the latter succeed.

## Dependencies
- Includes `cmBinUtilsLinuxELFLinker.h`.
- Includes `queue`.
- Includes `sstream`.
- Includes `unordered_set`.
- Includes `utility`.
- Includes `cm/memory`.
- Includes `cm/string_view`.
- Includes `cmsys/RegularExpression.hxx`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsLinuxELFLinker.h` is the closest local implementation/declaration partner.

## Risks
ELF resolution semantics are subtle, especially around RUNPATH vs RPATH inheritance, architecture matching, and ldconfig completeness. Mistakes here can either miss required shared libraries or accidentally pick the wrong architecture-compatible copy.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsLinuxELFLinker.cxx` with about 232 source lines. Contains platform-specific behavior beyond a single generic code path.
