# Research: sources/cmake/Tests/RunCMake/CMP0022/empty_vs6_2.cpp

## Purpose
This source fixture exists so the CMake test can trigger compilation, linking, or dependency discovery with a concrete input file.

## Important APIs/Data Structures
Headers: `empty.cpp` Key constructs: `#include "empty.cpp"`

## Control Flow
The file is intentionally linear and exists so the build can exercise compile-time behavior.

## Dependencies
Dependencies visible in the file include `empty.c`, header `empty.cpp`.

## Integration Points
Within the allowed subset, it is referenced by `CMP0022-NOWARN-shared.cmake`, `CMP0022-NOWARN-static-NEW.cmake`, `CMP0022-NOWARN-static.cmake`, `CMP0022-export-exe.cmake`, `CMP0022-export.cmake`. Its closest sibling integration points are `CMP0022-NOWARN-shared.cmake`, `CMP0022-NOWARN-static-NEW.cmake`, `CMP0022-NOWARN-static.cmake`, `CMP0022-export-exe.cmake`, `CMP0022-export.cmake`, `CMP0022-install-export.cmake`.

## Risks
Key risks are that policy-oriented expectations can become stale when defaults or diagnostics change upstream; the fixture is small, so silent semantic drift usually shows up only as build success/failure rather than rich runtime checks.

## Test/Build Signals
The main build signal is whether the compiler or linker consumes this file as expected, plus any dependency side effects or generated binaries referenced by sibling check scripts.
