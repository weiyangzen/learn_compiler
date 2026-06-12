# Research: sources/cmake/Tests/ExportImport/Import/Interface/CMakeLists.txt

## Purpose
Defines the CMake test scenario for `Interface` by declaring targets such as define_iface, headeronlytest_bld, headergentest_bld, interfacetest_bld and wiring the build/test conditions for this directory.

## Important APIs/Data Structures
- `include()`
- `add_library()`
- `set_property()`
- `add_executable()`
- `target_link_libraries()`
- `set()`
- `if()`
- `message()`
- target `define_iface` (interface)
- target `headeronlytest_bld` from `headeronlytest.cpp`

## Control Flow
Configuration proceeds through `include()`, `add_library()`, `set_property()`, `add_executable()`, `target_link_libraries()`, `macro()`with control decisions around `if()`, `foreach()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- link dependency `bld::headeronly`
- link dependency `bld::headergen`
- link dependency `bld::sharediface`
- link dependency `bld::source_target`
- link dependency `exp::source_target`
- link dependency `exp::headeronly`
- link dependency `exp::headergen`
- link dependency `exp::sharediface`
- link dependency `bld::pch_iface`
- link dependency `exp::pch_iface`

## Integration Points
- Referenced by `sources/cmake/Tests/Dependency/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/Environment/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`
- Referenced by `sources/cmake/Tests/ExternalProject/Example/CMakeLists.txt`

## Risks
- Probe-style configuration can become toolchain-sensitive because success depends on host compiler behavior, not just script syntax.

## Test/Build Signals
- Declares 11 target(s), which is the main build-time assertion surface.
- Uses `try_compile()`, so configure-time compiler success/failure is itself a test result.
