# Research: sources/cmake/Tests/ExportImport/Import/install-IMPORTED_RUNTIME_ARTIFACTS/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `install-IMPORTED_RUNTIME_ARTIFACTS` and encodes the configuration logic exercised by this directory.

## Important APIs/Data Structures
- `include()`
- `set()`
- `install()`

## Control Flow
Configuration proceeds through `include()`, `set()`, `install()`with control decisions around `install()`.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`

## Risks
- Install/export checks are sensitive to platform-specific artifact naming, path layout, and generator-expression evaluation.
- The file participates in platform-specific behavior, so portability expectations must be read narrowly.

## Test/Build Signals
- Exercises install/export behavior, indicating verification happens after generation or installation as well as compilation.
