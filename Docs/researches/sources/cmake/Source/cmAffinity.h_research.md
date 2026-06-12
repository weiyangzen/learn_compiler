# Research: sources/cmake/Source/cmAffinity.h

## Purpose
This header declares the processor-affinity query helper under the `cmAffinity` namespace. It is intentionally narrow: one function returns the processor indexes currently available to the process.

## Important APIs/Data Structures
- Exposes or references `cmAffinity`.

## Control Flow
There is no runtime control flow in this header; it exists to define declarations and types. Execution branches, validation, and state mutation happen in `sources/cmake/Source/cmAffinity.cxx`.

## Dependencies
- Includes `cmConfigure.h`.
- Includes `cstddef`.
- Includes `set`.

## Integration Points
Integrated with the surrounding CMake source layer through direct inclusion and calls from other Source translation units. The file primarily exchanges state through objects declared in the same Source subtree. The listed companion file `sources/cmake/Source/cmAffinity.cxx` is the closest local implementation/declaration partner.

## Risks
Risks are mostly contract-level: declaration drift, incomplete forward declarations, and build breakage from include changes. Behavior-specific risks live in the implementation file.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmAffinity.h` with about 13 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code. Header-only surface with about 13 lines; it contributes via compilation rather than standalone execution. Includes `cmConfigure.h` to inherit the project's configuration macros. The presence of companion `sources/cmake/Source/cmAffinity.cxx` is the main build signal that this declaration is exercised.
