# Research: sources/cmake/Tests/RunCMake/ABI/RunCMakeTest.cmake

## Purpose

`RunCMakeTest.cmake` defines a focused `RunCMake` scenario in the `RunCMake/ABI` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 15 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `include()`, `run_cmake()`, `if()`, `endif()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/ABI/C.cmake`, `sources/cmake/Tests/RunCMake/ABI/CUDA.cmake`, `sources/cmake/Tests/RunCMake/ABI/CXX.cmake`, `sources/cmake/Tests/RunCMake/ABI/OBJC.cmake`, `sources/cmake/Tests/RunCMake/ABI/OBJCXX.cmake`, `sources/cmake/Tests/RunCMake/ABI/TestBigEndian-NoLang.cmake`.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `include()`, `run_cmake()`, `if()`, `endif()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/ABI/C.cmake`, `sources/cmake/Tests/RunCMake/ABI/CUDA.cmake`, `sources/cmake/Tests/RunCMake/ABI/CXX.cmake`, `sources/cmake/Tests/RunCMake/ABI/OBJC.cmake`, `sources/cmake/Tests/RunCMake/ABI/OBJCXX.cmake`, `sources/cmake/Tests/RunCMake/ABI/TestBigEndian-NoLang.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `C-stdout.txt`, `C.cmake`, `CMakeLists.txt`, `CUDA.cmake`, `CXX-stdout.txt`, `CXX.cmake`, `OBJC.cmake`, `OBJCXX.cmake`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/ABI` test lane under `sources/cmake/Tests/RunCMake/ABI`. It is wired into configuration by `sources/cmake/Tests/RunCMake/ABI/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/ABI/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/ABI/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
