# Research: sources/cmake/Source/kwsys/testDynloadUse.c

## Purpose
`testDynloadUse.c` builds a higher-level loadable library whose exported entry point proves that a dynamically loaded library can call into another linked library.

## Important APIs/Data Structures
Its public API is the exported `int TestLoad()` function. Internally it depends on `TestDynamicLoaderImplSymbolPointer()` and `TestDynamicLoaderImplData` from `testDynloadImpl.h`.

## Control Flow
`TestLoad()` calls the imported symbol-pointer function and then returns the imported data value. The function body is minimal because the goal is to force the loader to resolve a transitive dependency.

## Dependencies
The file depends on `testDynloadImpl.h` and on the companion implementation library built from `testDynloadImpl.c`.

## Integration Points
`testDynamicLoader.cxx` loads the resulting library from a subdirectory on Windows and checks that `TestLoad` is discoverable when the `SearchBesideLibrary` flag is used. That makes this file the core of the dependent-DLL search-path test.

## Risks
This fixture is sensitive to runtime library placement and loader search rules. If the dependency resolution policy changes, the function export may still exist but the library may fail to load before lookup occurs.

## Test/Build Signals
The key signal is whether `testDynamicLoader.cxx` can open the library and find `TestLoad` only when the beside-library search option is enabled.
