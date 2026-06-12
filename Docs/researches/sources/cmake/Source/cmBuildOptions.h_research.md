# Research: sources/cmake/Source/cmBuildOptions.h

## Purpose
Defines build-option toggles and the package-resolution mode enum used by higher-level build orchestration. It is a compact configuration contract with constructor defaults.

## Important APIs/Data Structures
- Exposes or references `PackageResolveMode`.
- Exposes or references `cmBuildOptions`.

## Control Flow
There is no runtime algorithm here beyond field initialization. Consumers interpret `Clean`, `Fast`, and package-resolution choices elsewhere.

## Dependencies
- Includes `cmConfigure.h`.

## Integration Points
Integrated with the surrounding CMake source layer through direct inclusion and calls from other Source translation units. The file primarily exchanges state through objects declared in the same Source subtree.

## Risks
The main risk is semantic ambiguity: callers must agree on what each mode or flag means, because the struct itself performs no validation.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBuildOptions.h` with about 43 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code. Header-only surface with about 43 lines; it contributes via compilation rather than standalone execution. Includes `cmConfigure.h` to inherit the project's configuration macros.
