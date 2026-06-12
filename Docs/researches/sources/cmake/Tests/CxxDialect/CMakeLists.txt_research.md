# Research: sources/cmake/Tests/CxxDialect/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `CxxDialect` by declaring targets such as use_typeof, use_constexpr, CxxDialect and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `cmake_minimum_required()`
- `project()`
- `add_executable()`
- `set_property()`
- `try_compile()`
- `if()`
- `message()`
- `else()`
- target `use_typeof` from `use_typeof.cxx`
- target `use_constexpr` from `use_constexpr.cxx`

## Control Flow
Configuration proceeds through `cmake_minimum_required()`, `project()`, `add_executable()`, `set_property()`, `try_compile()`, `if()`with control decisions around `try_compile()`, `if()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`

## Risks
- Probe-style configuration can become toolchain-sensitive because success depends on host compiler behavior, not just script syntax.

## Test/Build Signals
- Declares 3 target(s), which is the main build-time assertion surface.
- Uses `try_compile()`, so configure-time compiler success/failure is itself a test result.
