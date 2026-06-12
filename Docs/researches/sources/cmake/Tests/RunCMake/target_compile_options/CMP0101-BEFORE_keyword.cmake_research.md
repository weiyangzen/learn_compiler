# Research: sources/cmake/Tests/RunCMake/target_compile_options/CMP0101-BEFORE_keyword.cmake

## Purpose
Configure-time scenario file for the `target_compile_options` RunCMake suite. It encodes one named regression or success case selected by the shared harness through the file basename `CMP0101-BEFORE_keyword`.

## Important APIs/Data Structures
The file mainly exercises `enable_language(...)`, `cmake_policy(...)`, `add_executable(...)`, `target_compile_options(...)`. The important data it defines are ordinary CMake variables, properties, or generator expressions whose values become the observable behavior under test.

## Control Flow
Execution is linear at configure time: RunCMake includes this file, the commands inside mutate the current project/test state, and the harness then compares emitted diagnostics, cached properties, or later build output against sibling fixtures. Related local harness files: `CMP0101-BEFORE_keyword-stderr.txt`, `CMakeLists.txt`, `RunCMakeTest.cmake`. Structure preview: enable_language(C) cmake_policy (SET CMP0101 OLD) add_executable (CMP0101_OLD CMP0101.c) target_compile_options (CMP0101_OLD PRIVATE -UBEFORE_KEYWORD) target_compile_options (CMP0101_OLD BEFORE PRIVATE -DBEFORE_KEYWOR...

## Dependencies
Depends on the shared `RunCMake` helpers indirectly, on any sibling fixture files matched by basename, and on source/header assets in the same directory when the scenario configures real targets.

## Integration Points
Integrated as one leaf scenario under `/home/sansha-2/Github/learn_compiler/sources/cmake/Tests/RunCMake/target_compile_options/RunCMakeTest.cmake` or the directory `CMakeLists.txt`; its basename is the contract the harness uses to locate expected stdout/stderr/result fixtures.

## Risks
These scripts are usually tiny but semantically sharp: a one-line change can flip policy mode, alter expected diagnostics, or make a fixture pair stop matching the harness assumptions.

## Test/Build Signals
Test/build signal comes from the surrounding RunCMake invocation: success cases must configure or build cleanly, while negative cases must emit the exact class of error encoded in neighboring expectation files.
