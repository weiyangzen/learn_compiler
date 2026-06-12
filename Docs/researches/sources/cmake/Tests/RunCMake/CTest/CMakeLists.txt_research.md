# Research: sources/cmake/Tests/RunCMake/CTest/CMakeLists.txt

File profile: nested CMake project file; 5 lines / 128 characters.
Suite context: `CTest`. RunCMake coverage for `include(CTest)`, policy behavior, and generated `CTestTestfile.cmake` semantics.

## Purpose
This project file defines the minimal build graph needed by the `CTest` RunCMake scenario. It wires targets, properties, and package or test metadata so the harness can configure a reproducible fixture tree.

## Important APIs/Data Structures
Key commands: `include()`. Included modules: `${RunCMake_TEST}.cmake`.

## Control Flow
Control flow branches on generator, packaging mode, platform, or policy variables through `if()` blocks.

## Dependencies
Direct script dependencies include `${RunCMake_TEST}.cmake`.

## Integration Points
The file is consumed indirectly through `CTest` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CTest/CMakeLists.txt` is part of the test contract.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
Build/test signals come from successful configure or script execution around `include()`, plus any explicit `message(FATAL_ERROR)` or verifier failures.
