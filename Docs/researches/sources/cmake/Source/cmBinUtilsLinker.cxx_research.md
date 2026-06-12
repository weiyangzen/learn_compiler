# Research: sources/cmake/Source/cmBinUtilsLinker.cxx

## Purpose
Provides shared runtime-dependency-linker helpers that platform-specific scanners build on. It centralizes archive ownership, error recording, and path normalization policy.

## Important APIs/Data Structures
- Exposes or references `cmBinUtilsLinker::cmBinUtilsLinker`.
- Exposes or references `cmBinUtilsLinker::SetError`.
- Exposes or references `cmBinUtilsLinker::NormalizePath`.
- Depends on `cmMakefile.h` for core behavior.
- Depends on `cmRuntimeDependencyArchive.h` for core behavior.

## Control Flow
The constructor stores the archive pointer, `SetError` forwards text into the archive, and `NormalizePath` canonicalizes a candidate path through `cmCMakePath` and then applies policy `CMP0207` to decide whether normalization should be warning-only or strict.

## Dependencies
- Includes `cmBinUtilsLinker.h`.
- Includes `utility`.
- Includes `cmCMakePath.h`.
- Includes `cmMakefile.h`.
- Includes `cmPolicies.h`.
- Includes `cmRuntimeDependencyArchive.h`.
- Includes `cmStringAlgorithms.h`.

## Integration Points
Integrated with `cmRuntimeDependencyArchive` and the file(GET_RUNTIME_DEPENDENCIES) pipeline. Platform-specific linkers call the tool readers, and both feed resolved/unresolved paths back into the archive. The listed companion file `sources/cmake/Source/cmBinUtilsLinker.h` is the closest local implementation/declaration partner.

## Risks
Even small normalization changes can alter the key used to deduplicate runtime dependencies across platforms. The policy gate means callers may observe different behavior depending on project policy settings.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBinUtilsLinker.cxx` with about 44 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
