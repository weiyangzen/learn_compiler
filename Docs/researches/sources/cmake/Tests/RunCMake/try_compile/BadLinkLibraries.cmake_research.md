# Research: sources/cmake/Tests/RunCMake/try_compile/BadLinkLibraries.cmake

## Purpose
Configure-time scenario file for the `try_compile` RunCMake suite. It encodes one named regression or success case selected by the shared harness through the file basename `BadLinkLibraries`.

## Important APIs/Data Structures
The file mainly exercises `include(...)`, `add_custom_target(...)`, `try_compile(...)`. The important data it defines are ordinary CMake variables, properties, or generator expressions whose values become the observable behavior under test.

## Control Flow
Execution is linear at configure time: RunCMake includes this file, the commands inside mutate the current project/test state, and the harness then compares emitted diagnostics, cached properties, or later build output against sibling fixtures. Related local harness files: `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `CMakeLists.txt`, `RunCMakeTest.cmake`. Structure preview: include(${CMAKE_CURRENT_SOURCE_DIR}/${try_compile_DEFS}) add_custom_target(not_a_library) try_compile(RESULT ${try_compile_bindir_or_SOURCES} ${CMAKE_CURRENT_SOURCE_DIR}/src.c LINK_LIBRARIES not_a_library)

## Dependencies
Depends on the shared `RunCMake` helpers indirectly, on any sibling fixture files matched by basename, and on source/header assets in the same directory when the scenario configures real targets.

## Integration Points
Integrated as one leaf scenario under `/home/sansha-2/Github/learn_compiler/sources/cmake/Tests/RunCMake/try_compile/RunCMakeTest.cmake` or the directory `CMakeLists.txt`; its basename is the contract the harness uses to locate expected stdout/stderr/result fixtures.

## Risks
These scripts are usually tiny but semantically sharp: a one-line change can flip policy mode, alter expected diagnostics, or make a fixture pair stop matching the harness assumptions.

## Test/Build Signals
Test/build signal comes from the surrounding RunCMake invocation: success cases must configure or build cleanly, while negative cases must emit the exact class of error encoded in neighboring expectation files.
