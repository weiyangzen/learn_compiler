# Research: sources/cmake/Tests/RunCMake/ABI/OBJCXX.cmake

## Purpose

`OBJCXX.cmake` defines a focused `RunCMake` scenario in the `RunCMake/ABI` test family. It encodes the configure/build expectations, policy settings, and helper invocations needed to verify one edge case of CMake behavior over roughly 13 source lines.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `enable_language()`, `if()`, `return()`, `endif()`, `message()`, `include()`, `test_big_endian()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/RunCMake/ABI/C.cmake`, `sources/cmake/Tests/RunCMake/ABI/CXX.cmake`, `sources/cmake/Tests/RunCMake/ABI/OBJC.cmake`. Important literal parameters include `^(BIG_ENDIAN|LITTLE_ENDIAN)$`, `;ppc|ppc;`, `CMAKE_OBJCXX_BYTE_ORDER has unexpected value '${CMAKE_OBJCXX_BYTE_ORDER}'`, `BIG_ENDIAN`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `enable_language()`, `if()`, `return()`, `endif()`, `message()`, `include()`, `test_big_endian()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

It participates in the `RunCMake` driver rooted at `sources/cmake/Tests/RunCMake/ABI/RunCMakeTest.cmake`. The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/RunCMake/ABI/C.cmake`, `sources/cmake/Tests/RunCMake/ABI/CXX.cmake`, `sources/cmake/Tests/RunCMake/ABI/OBJC.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `C-stdout.txt`, `C.cmake`, `CMakeLists.txt`, `CUDA.cmake`, `CXX-stdout.txt`, `CXX.cmake`, `OBJC.cmake`, `RunCMakeTest.cmake`. External tool dependencies are CMake itself plus whatever platform/compiler SDKs the scenario intentionally probes.

## Integration Points

The file integrates into the `RunCMake/ABI` test lane under `sources/cmake/Tests/RunCMake/ABI`. It is wired into configuration by `sources/cmake/Tests/RunCMake/ABI/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/ABI/RunCMakeTest.cmake`.

## Risks

The main risk is false confidence in the scenario setup: small changes to policy defaults, platform variables, expected diagnostics, or helper-command ordering can make the test pass while no longer exercising the intended CMake edge case.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/ABI/RunCMakeTest.cmake`. Relevant signals are configure-time success/failure, expected diagnostics, and whether the build graph or platform probe matches the scenario encoded by the test.
