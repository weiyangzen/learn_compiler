# Research: sources/cmake/Source/cmAuxSourceDirectoryCommand.cxx

## Purpose
Implements `aux_source_directory()` by scanning a directory for source-like files and storing the resulting list in a makefile definition. It is a filesystem-driven helper rather than a target constructor.

## Important APIs/Data Structures
- Primary entry point is `cmAuxSourceDirectoryCommand`.
- Exposes or references `cmSystemTools::FileIsFullPath`.
- Exposes or references `cmList::to_string`.
- Depends on `cmExecutionStatus.h` for core behavior.
- Depends on `cmMakefile.h` for core behavior.
- Depends on `cmSystemTools.h` for core behavior.

## Control Flow
The command validates the two-argument form, resolves the template directory path, opens it through `cmsys::Directory`, filters filenames through the makefile's source-file recognition path, accumulates matching paths into a `cmList`, and finally defines the requested variable.

## Dependencies
- Includes `cmAuxSourceDirectoryCommand.h`.
- Includes `algorithm`.
- Includes `cstddef`.
- Includes `utility`.
- Includes `cm/string_view`.
- Includes `cmsys/Directory.hxx`.
- Includes `cmExecutionStatus.h`.
- Includes `cmList.h`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmAuxSourceDirectoryCommand.h` is the closest local implementation/declaration partner.

## Risks
Directory scanning is inherently order- and filesystem-sensitive, and the command predates more explicit source-listing patterns. Changes here can affect reproducibility or unexpectedly add/remove files from builds.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmAuxSourceDirectoryCommand.cxx` with about 75 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
