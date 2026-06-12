# Research: sources/cmake/Source/cmFindLibraryCommand.h

## Purpose
`cmFindLibraryCommand` declares the concrete `find_library` command on top of `cmFindBase`, adding the library-specific search entry point and helper methods for architecture and framework-aware searching.

## Important APIs/Data Structures
- Public API: constructor and `InitialPass`.
- Protected helpers `AddArchitecturePaths`, `AddArchitecturePath`, and `FindLibrary`.
- Private helpers split the actual search into normal-library and framework-library variants, each supporting names-per-dir and dirs-per-name traversal.
- The free function `cmFindLibrary` exposes the command to the interpreter layer.

## Control Flow
The header suggests a staged algorithm: parse and prepare using the shared base, adjust search paths for architecture conventions, then choose framework or normal library search routines based on policy flags and names-per-dir mode.

## Dependencies
It depends directly on `cmFindBase` and forward-declares `cmExecutionStatus`.

## Integration Points
This class is the library-search specialization of the broader `find_*` subsystem, consuming shared path, cache, validator, and debug logic from `cmFindBase`.

## Risks
The split between protected and private helpers means subclasses could alter architecture handling but not the internal normal/framework search decomposition. Because the header exposes no additional state fields, many semantics are inherited implicitly from `cmFindBase`, which can obscure the real behavior surface.

## Test/Build Signals
Tests should focus on library-specific outcomes: framework ordering, architecture suffixes, and names-per-dir behavior. Header build risk is low to moderate.
