# Research: sources/cmake/Tests/QtAutogen/RerunUicOnFileChange/CMakeLists.txt

## Purpose

`CMakeLists.txt` is the local build recipe for the `QtAutogen/RerunUicOnFileChange` fixture set. It assembles the nearby sources into targets, toggles Qt AUTOGEN-related properties, and preserves the exact source-layout conditions that the test is meant to exercise.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `cmake_minimum_required()`, `project()`, `include()`, `set()`, `macro()`, `message()`, `execute_process()`, `endmacro()`, `if()`, `else()`, `endif()`, `configure_file()`. Important literal parameters include `../AutogenGuiTest.cmake`, `${CMAKE_CURRENT_SOURCE_DIR}/UicOnFileChange`, `${CMAKE_CURRENT_BINARY_DIR}/UicOnFileChange`, `${CMAKE_CURRENT_BINARY_DIR}/UicOnFileChange-build`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `cmake_minimum_required()`, `project()`, `include()`, `set()`, `macro()`, `message()`, `execute_process()`, `endmacro()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

External tool dependencies are CMake itself plus the Qt toolchain and generated-code helpers selected by the test harness.

## Integration Points

The file integrates into the `QtAutogen/RerunUicOnFileChange` test lane under `sources/cmake/Tests/QtAutogen/RerunUicOnFileChange`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/RerunUicOnFileChange/CMakeLists.txt`.

## Risks

The main risk is false confidence in CMake AUTOGEN behavior: small changes to policy defaults, include directory ordering, generated-file names, or target properties can make the test pass for the wrong reason or stop exercising the intended Qt edge case.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/RerunUicOnFileChange/CMakeLists.txt`. Relevant signals are configure-time success/failure, expected policy warnings, and whether moc/uic/rcc-related helper steps appear in the build graph as intended.
