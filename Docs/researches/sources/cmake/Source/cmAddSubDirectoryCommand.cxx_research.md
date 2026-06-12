# Research: sources/cmake/Source/cmAddSubDirectoryCommand.cxx

## Purpose
Implements `add_subdirectory()` by validating source/binary directory arguments, normalizing paths, and scheduling a nested makefile for processing.

## Important APIs/Data Structures
- Primary entry point is `cmAddSubDirectoryCommand`.
- Exposes or references `cmSystemTools::FileIsFullPath`.
- Exposes or references `cmSystemTools::FileIsDirectory`.
- Exposes or references `cmSystemTools::CollapseFullPath`.
- Exposes or references `cmSystemTools::IsSubDirectory`.
- Depends on `cmExecutionStatus.h` for core behavior.

## Control Flow
The function parses optional modifiers like `EXCLUDE_FROM_ALL` and `SYSTEM`, resolves the source path relative to the current source directory unless already absolute, checks that the source directory exists, computes or validates the binary directory, enforces in-source/out-of-source layout constraints, and finally forwards the normalized directories and flags to the makefile.

## Dependencies
- Includes `cmAddSubDirectoryCommand.h`.
- Includes `cstring`.
- Includes `cm/string_view`.
- Includes `cmExecutionStatus.h`.
- Includes `cmMakefile.h`.
- Includes `cmRange.h`.
- Includes `cmStringAlgorithms.h`.
- Includes `cmSystemTools.h`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmAddSubDirectoryCommand.h` is the closest local implementation/declaration partner.

## Risks
Directory normalization is subtle because it mixes source-tree, binary-tree, and relative-path semantics. Regressions here can cause duplicate subdirectory processing, in-source pollution, or confusing path diagnostics.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmAddSubDirectoryCommand.cxx` with about 120 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
