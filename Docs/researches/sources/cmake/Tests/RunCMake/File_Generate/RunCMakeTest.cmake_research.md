# Research: sources/cmake/Tests/RunCMake/File_Generate/RunCMakeTest.cmake

## Purpose
Acts as the top-level RunCMake harness for the `File_Generate` suite, enumerating cases, configuring per-case options, and performing post-build validation when needed.

## Important APIs/Data Structures
Key CMake entry points include `include()`, `run_cmake()`, `if()`, `endif()`, `file()`, `message()`, `foreach()`, `endforeach()`, `set()`, `unset()`.

## Control Flow
The harness includes `RunCMake`, dispatches cases such as `CMP0070-NEW`, `CMP0070-OLD`, `CMP0070-WARN`, `SourceProperty`, `SourceProperty-CMP0070-NEW`, `SourceProperty-CMP0070-OLD`, `CommandConflict`, `OutputConflict`, and conditionally performs extra reads/builds/installs depending on generator, platform, or locale gates.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/File_Generate/CMakeLists.txt`, `include(RunCMake)`.

## Integration Points
## Integration points
declared or included from `sources/cmake/Tests/RunCMake/File_Generate/CMakeLists.txt`, serves as the subtree entry point for CTest/RunCMake execution.

## Risks
Primary risks are platform-specific branches can leave some scenarios under-tested on other generators/hosts; tests depend on exact failure timing and message text, so innocuous command changes can flip expectations.

## Test/Build Signals
## Test/build signals
invokes cases such as `CMP0070-NEW`, `CMP0070-OLD`, `CMP0070-WARN`, `SourceProperty`, `SourceProperty-CMP0070-NEW`, `SourceProperty-CMP0070-OLD`; exercises commands `run_cmake()`, `file()`.
