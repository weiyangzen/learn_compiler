# Research: sources/cmake/Tests/RunCMake/target_link_libraries/StaticPrivateDepNotExported.cmake

## Purpose
Configure-time scenario file for the `target_link_libraries` RunCMake suite. It encodes one named regression or success case selected by the shared harness through the file basename `StaticPrivateDepNotExported`.

## Important APIs/Data Structures
The file mainly exercises `enable_language(...)`, `add_library(...)`, `target_link_libraries(...)`, `install(...)`. The important data it defines are ordinary CMake variables, properties, or generator expressions whose values become the observable behavior under test.

## Control Flow
Execution is linear at configure time: RunCMake includes this file, the commands inside mutate the current project/test state, and the harness then compares emitted diagnostics, cached properties, or later build output against sibling fixtures. Related local harness files: `StaticPrivateDepNotExported-result.txt`, `StaticPrivateDepNotExported-stderr.txt`, `CMakeLists.txt`, `RunCMakeTest.cmake`. Structure preview: enable_language(C) add_library(foo STATIC empty.c) add_library(not_exported STATIC empty.c) target_link_libraries(foo PRIVATE not_exported) install(TARGETS foo EXPORT Exp DESTINATION lib) install(EXPORT Exp DESTINATIO...

## Dependencies
Depends on the shared `RunCMake` helpers indirectly, on any sibling fixture files matched by basename, and on source/header assets in the same directory when the scenario configures real targets.

## Integration Points
Integrated as one leaf scenario under `/home/sansha-2/Github/learn_compiler/sources/cmake/Tests/RunCMake/target_link_libraries/RunCMakeTest.cmake` or the directory `CMakeLists.txt`; its basename is the contract the harness uses to locate expected stdout/stderr/result fixtures.

## Risks
These scripts are usually tiny but semantically sharp: a one-line change can flip policy mode, alter expected diagnostics, or make a fixture pair stop matching the harness assumptions.

## Test/Build Signals
Test/build signal comes from the surrounding RunCMake invocation: success cases must configure or build cleanly, while negative cases must emit the exact class of error encoded in neighboring expectation files.
