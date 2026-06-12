# Research: sources/cmake/Tests/RunCMake/FileSet-SOURCES/independent.c

## Purpose
Provides a small fixture source/header used by the `FileSet-SOURCES` tests to drive compilation, source grouping, or file-set membership checks.

## Important APIs/Data Structures
The fixture exposes small C/C++ declarations such as `independent()`, enough to participate in target or file-set enumeration without adding unrelated logic.

## Control Flow
Control flow is intentionally trivial so the test exercises build-system metadata rather than program behavior.

## Dependencies
Dependencies are listed neighbor `sources/cmake/Tests/RunCMake/FileSet-SOURCES/CMakeLists.txt`, listed neighbor `sources/cmake/Tests/RunCMake/FileSet-SOURCES/RunCMakeTest.cmake`, whatever target or file set declares this path in the paired CMake fixture.

## Integration Points
## Integration points
directly orchestrated by `sources/cmake/Tests/RunCMake/FileSet-SOURCES/RunCMakeTest.cmake`, declared or included from `sources/cmake/Tests/RunCMake/FileSet-SOURCES/CMakeLists.txt`, referenced by target, source-group, or file-set declarations that feed configure/build metadata.

## Risks
Primary risks are tiny fixtures can mask regressions if a test accidentally relies only on file presence instead of richer semantics.

## Test/Build Signals
## Test/build signals
its build/configure visibility is the main success signal; covered from harness `sources/cmake/Tests/RunCMake/FileSet-SOURCES/RunCMakeTest.cmake`.
