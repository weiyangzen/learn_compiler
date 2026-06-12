# Research: sources/gcc/gcc/ada/version.c

## Purpose
This file exposes the GCC/GNAT version string through a writable-sized C array for Ada-side consumption.

## Important APIs/data structures
- Defines `gnat_version_string[VER_LEN_MAX]` initialized from `version_string`.
- `VER_LEN_MAX` is documented as needing to stay in sync with `Gnatvsn.Ver_Len_Max`.

## Control flow
- No control flow; the file is one static initialization unit.

## Dependencies
- Includes `version.h` for `version_string`.
- Relies on synchronization with Ada package `Gnatvsn`.

## Integration points
- Used anywhere Ada runtime/compiler code needs the version text in a C-visible symbol rather than through preprocessor macros.

## Risks
- If `version_string` ever exceeds `VER_LEN_MAX`, initialization semantics become problematic.
- The explicit synchronization comment is a maintenance hotspot.

## Test/build signals
- Build-time signal is simple successful compilation and linkage against `version.h`.
- No dedicated tests are present; failures would surface when querying or copying version strings.
