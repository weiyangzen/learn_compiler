# Research: sources/cmake/Source/kwsys/testDynload.c

## Purpose
`testDynload.c` defines the simplest shared-library fixture used by `testDynamicLoader.cxx` to verify exported function and data symbol lookup.

## Important APIs/Data Structures
It exports `int TestDynamicLoaderData` and `void TestDynamicLoaderSymbolPointer(void)` through the `DL_EXPORT` macro, which maps to `__declspec(dllexport)` on Windows and an empty definition elsewhere.

## Control Flow
There is no control flow beyond static symbol definition. The translation unit exists solely so the build can produce a loadable library with known exports.

## Dependencies
The file depends on `testDynload.h` for the data declaration and on platform compiler support for `__declspec(dllexport)` when building on Windows.

## Integration Points
`testDynamicLoader.cxx` opens the resulting library and probes both `TestDynamicLoaderSymbolPointer` and `TestDynamicLoaderData`. The exported names are the contract that test relies on.

## Risks
The main risk is symbol visibility drift. Changing calling conventions, export attributes, or build type could make the expected symbol names unavailable to `DynamicLoader`.

## Test/Build Signals
This file itself has no runtime. Its build artifact is the signal: if the resulting library exports the expected names, `testDynamicLoader.cxx` can pass its lookup checks.
