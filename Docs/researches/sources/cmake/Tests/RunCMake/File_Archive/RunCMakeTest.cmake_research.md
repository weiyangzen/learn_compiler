# Research: sources/cmake/Tests/RunCMake/File_Archive/RunCMakeTest.cmake

## Purpose
Acts as the top-level RunCMake harness for the `File_Archive` suite, enumerating cases, configuring per-case options, and performing post-build validation when needed.

## Important APIs/Data Structures
Key CMake entry points include `include()`, `run_cmake()`, `if()`, `cmake_host_system_information()`, `message()`, `endif()`, `else()`, `run_cmake_script()`.

## Control Flow
The harness includes `RunCMake`, dispatches cases such as `7zip`, `7zip-none`, `7zip-bz2`, `7zip-gz`, `7zip-lzma`, `7zip-lzma2`, `7zip-ppmd`, `gnutar`, and conditionally performs extra reads/builds/installs depending on generator, platform, or locale gates.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/File_Archive/CMakeLists.txt`, `include(RunCMake)`.

## Integration Points
## Integration points
declared or included from `sources/cmake/Tests/RunCMake/File_Archive/CMakeLists.txt`, serves as the subtree entry point for CTest/RunCMake execution.

## Risks
Primary risks are conditional coverage gaps when Python is unavailable; platform-specific branches can leave some scenarios under-tested on other generators/hosts.

## Test/Build Signals
## Test/build signals
invokes cases such as `7zip`, `7zip-none`, `7zip-bz2`, `7zip-gz`, `7zip-lzma`, `7zip-lzma2`; exercises commands `run_cmake()`, `run_cmake_script()`.
