# Research: sources/cmake/Source/cmBuildDatabase.h

## Purpose
Declares the structured in-memory schema for module compile databases: `TranslationUnit`, `Set`, lookup-table helpers, and the load/write/merge/for-target APIs. This file is the contract between generator code and the JSON implementation.

## Important APIs/Data Structures
- Exposes or references `cmGeneratorTarget`.
- Exposes or references `cmBuildDatabase`.
- Exposes or references `HasPlaceholderNames`.
- Exposes or references `Write`.

## Control Flow
The header itself has no runtime branching beyond field defaults. Control flow lives in the companion implementation that populates and serializes these structures.

## Dependencies
- Includes `cmConfigure.h`.
- Includes `map`.
- Includes `memory`.
- Includes `string`.
- Includes `vector`.
- Includes `cm/optional`.

## Integration Points
Integrated with the surrounding CMake source layer through direct inclusion and calls from other Source translation units. The file primarily exchanges state through objects declared in the same Source subtree. The listed companion file `sources/cmake/Source/cmBuildDatabase.cxx` is the closest local implementation/declaration partner.

## Risks
Any layout or naming change here is effectively a schema change for callers. The biggest risk is losing alignment between the public structure fields and the JSON reader/writer logic.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBuildDatabase.h` with about 62 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code. Header-only surface with about 62 lines; it contributes via compilation rather than standalone execution. Includes `cmConfigure.h` to inherit the project's configuration macros. The presence of companion `sources/cmake/Source/cmBuildDatabase.cxx` is the main build signal that this declaration is exercised.
