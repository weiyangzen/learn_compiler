# Research: sources/cmake/Source/kwsys/testDynamicLoader.cxx

## Purpose
`testDynamicLoader.cxx` is a cross-platform functional test for `kwsys::DynamicLoader`, verifying library open, symbol lookup, close behavior, and Windows search-path handling.

## Important APIs/Data Structures
The central APIs are `DynamicLoader::OpenLibrary`, `GetSymbolAddress`, `CloseLibrary`, `LastError`, `LibPrefix`, `LibExtension`, and the Windows-only `SearchBesideLibrary` flag. Helper state is built around `GetLibName` and `TestDynamicLoader`, and the source also references the exported symbol `TestDynamicLoaderData` declared in `testDynload.h`.

## Control Flow
If invoked with two extra arguments, the test probes the user-specified library and symbol directly. Otherwise it runs a matrix of expected success and failure cases: nonexistent libraries, invalid binary files, Linux `libdl` probes, the generated `TestDynload` library’s function and data exports, and on Windows the dependent-library case in `dynloaddir`. Each case is routed through `TestDynamicLoader`, which checks whether open, lookup, and close outcomes match expectations.

## Dependencies
The file depends on `DynamicLoader.hxx`, OS headers for debugger suppression or glibc library-name helpers, `testSystemTools.h` for runtime directories, and `testDynload.h` for semantic linkage to the generated test library’s data symbol.

## Integration Points
This test integrates with the companion dynamic-loading fixtures: `testDynload.c`, `testDynloadImpl.c`, `testDynloadImpl.h`, and `testDynloadUse.c`. It also depends on build-system-provided runtime output directory macros when constructing library paths.

## Risks
Dynamic loading is one of the most platform-fragile areas in kwsys. Expected symbol names differ by platform and decoration rules, Apple skips close-result checking, and Linux behavior depends on the exact `libdl` packaging. Any mismatch between build layout macros and actual artifact placement will also fail the test.

## Test/Build Signals
The executable returns non-zero if any open/lookup/close expectation is violated. Its stderr output includes `DynamicLoader::LastError()` for failed cases, making loader regressions relatively diagnosable.
