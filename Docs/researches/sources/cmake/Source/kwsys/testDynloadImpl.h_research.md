# Research: sources/cmake/Source/kwsys/testDynloadImpl.h

## Purpose
`testDynloadImpl.h` declares the exported API of the secondary dynamic-loading fixture library.

## Important APIs/Data Structures
It defines the import/export macro `DLIMPL_EXPORT`, switching between `dllimport` and `dllexport` on Windows depending on `BUILDING_TestDynloadImpl`, and declares `TestDynamicLoaderImplData` plus `TestDynamicLoaderImplSymbolPointer()`.

## Control Flow
There is no runtime control flow; the header is strictly ABI declaration metadata.

## Dependencies
The header depends on build-system control of `BUILDING_TestDynloadImpl` and Windows compiler support for DLL import/export annotations.

## Integration Points
`testDynloadImpl.c` uses the declarations to define the exported symbols, and `testDynloadUse.c` consumes them when building the dependent test library.

## Risks
Incorrect import/export decoration can break either library creation or dependent linking, especially on Windows where symbol visibility is explicit.

## Test/Build Signals
The header’s correctness is reflected in whether the dependent library chain builds and whether `testDynamicLoader.cxx` can execute the Windows dependent-load scenario successfully.
