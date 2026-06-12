# Research: sources/cmake/Tests/RunCMake/FileSetProperties/RunCMakeTest.cmake

## Purpose
Acts as the top-level RunCMake harness for the `FileSetProperties` suite, enumerating cases, configuring per-case options, and performing post-build validation when needed.

## Important APIs/Data Structures
Key CMake entry points include `include()`, `run_cmake()`.

## Control Flow
The harness includes `RunCMake`, dispatches cases such as `ReadOnly-Properties`, `TYPE`, `SCOPE`, `SOURCES`, `BASE_DIRS`, and conditionally performs extra reads/builds/installs depending on generator, platform, or locale gates.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/FileSetProperties/CMakeLists.txt`, `include(RunCMake)`.

## Integration Points
## Integration points
declared or included from `sources/cmake/Tests/RunCMake/FileSetProperties/CMakeLists.txt`, serves as the subtree entry point for CTest/RunCMake execution.

## Risks
Primary risks are fixture drift relative to the surrounding harness or generated outputs.

## Test/Build Signals
## Test/build signals
invokes cases such as `ReadOnly-Properties`, `TYPE`, `SCOPE`, `SOURCES`, `BASE_DIRS`; exercises commands `run_cmake()`.
