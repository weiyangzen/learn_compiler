# Research: sources/cmake/Tests/QtAutogen/RerunMocBasic/MocBasic/CMakeLists.txt

## Purpose

`CMakeLists.txt` is the local build recipe for the `QtAutogen/RerunMocBasic` fixture set. It assembles the nearby sources into targets, toggles Qt AUTOGEN-related properties, and preserves the exact source-layout conditions that the test is meant to exercise.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `cmake_minimum_required()`, `project()`, `include()`, `set()`, `add_custom_command()`, `add_executable()`, `target_include_directories()`, `target_link_libraries()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/QtAutogen/RerunMocBasic/MocBasic/plainobject.cpp`, `sources/cmake/Tests/QtAutogen/RerunMocBasic/MocBasic/plainobject.h`. Important literal parameters include `../../AutogenCoreTest.cmake`, `$<TARGET_FILE:mocBasic>`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `cmake_minimum_required()`, `project()`, `include()`, `set()`, `add_custom_command()`, `add_executable()`, `target_include_directories()`, `target_link_libraries()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/QtAutogen/RerunMocBasic/MocBasic/plainobject.cpp`, `sources/cmake/Tests/QtAutogen/RerunMocBasic/MocBasic/plainobject.h`. Its main concrete dependencies are the sibling fixture files it configures: `input.txt`, `plainobject.cpp`, `plainobject.h`. External tool dependencies are CMake itself plus the Qt toolchain and generated-code helpers selected by the test harness.

## Integration Points

The file integrates into the `QtAutogen/RerunMocBasic` test lane under `sources/cmake/Tests/QtAutogen/RerunMocBasic/MocBasic`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/RerunMocBasic/MocBasic/CMakeLists.txt`.

## Risks

The main risk is false confidence in CMake AUTOGEN behavior: small changes to policy defaults, include directory ordering, generated-file names, or target properties can make the test pass for the wrong reason or stop exercising the intended Qt edge case.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/RerunMocBasic/MocBasic/CMakeLists.txt`. Relevant signals are configure-time success/failure, expected policy warnings, and whether moc/uic/rcc-related helper steps appear in the build graph as intended.
