# Research: sources/cmake/Tests/RunCMake/FileSet-SOURCES/RunCMakeTest.cmake

## Purpose
Acts as the top-level RunCMake harness for the `FileSet-SOURCES` suite, enumerating cases, configuring per-case options, and performing post-build validation when needed.

## Important APIs/Data Structures
Key CMake entry points include `include()`, `function()`, `if()`, `set()`, `else()`, `endif()`, `run_cmake_with_options()`, `foreach()`, `run_cmake_command()`, `endforeach()`.

## Control Flow
The harness includes `RunCMake`, dispatches cases such as `test`, `test}-${target`, `test}-build`, `FileNoExist`, `TargetProperties`, `FileSetFramework1`, `IndependentFilesWarning`, `name}Export`, and conditionally performs extra reads/builds/installs depending on generator, platform, or locale gates.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/FileSet-SOURCES/CMakeLists.txt`, `include(RunCMake)`.

## Integration Points
## Integration points
declared or included from `sources/cmake/Tests/RunCMake/FileSet-SOURCES/CMakeLists.txt`, serves as the subtree entry point for CTest/RunCMake execution.

## Risks
Primary risks are platform-specific branches can leave some scenarios under-tested on other generators/hosts.

## Test/Build Signals
## Test/build signals
invokes cases such as `test`, `test}-${target`, `test}-build`, `FileNoExist`, `TargetProperties`, `FileSetFramework1`; exercises commands `run_cmake_command()`.
