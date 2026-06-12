# Research: sources/cmake/Auxiliary/cmake.m4

## Purpose
- This Autoconf macro file bridges Autotools callers to CMake queries. It defines macros that locate the `cmake` executable and ask CMake to resolve package compiler/link flags.

## Important APIs/Data Structures
- Autoconf macros exported: `CMAKE_FIND_BINARY, CMAKE_FIND_PACKAGE`
- Exposes environment/config variables `CMAKE_BINARY, $1`

## Control Flow
- Autoconf expands the macros at configure time: first find `cmake`, then run `cmake --find-package` in compile and link modes, and finally dispatch to caller-provided success or failure actions.

## Dependencies
- Depends on Autoconf macro expansion plus a reachable `cmake` binary in the environment.

## Integration Points
- Integrates Autoconf-based projects with CMake package metadata, letting older configure scripts reuse newer package discovery logic.

## Risks
- Shelling out to `cmake --find-package` makes configure results sensitive to host PATH, compiler-id assumptions, and package metadata installed on the machine.

## Test/Build Signals
- Verification comes from Autoconf configure runs that successfully discover packages and populate the expected `*_FLAGS`/`*_LIBS` variables.
