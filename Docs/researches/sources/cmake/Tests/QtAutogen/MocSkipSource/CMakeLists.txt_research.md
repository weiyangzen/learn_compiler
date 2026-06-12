# Research: sources/cmake/Tests/QtAutogen/MocSkipSource/CMakeLists.txt

## Purpose

`CMakeLists.txt` is the local build recipe for the `QtAutogen/MocSkipSource` fixture set. It assembles the nearby sources into targets, toggles Qt AUTOGEN-related properties, and preserves the exact source-layout conditions that the test is meant to exercise.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `cmake_minimum_required()`, `project()`, `include()`, `qtx_wrap_cpp()`, `set()`, `set_property()`, `add_executable()`, `target_link_libraries()`, `if()`, `return()`, `endif()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemA.cpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemA.hpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemB.cpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemB.hpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemC.cpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemC.hpp`. Important literal parameters include `../AutogenCoreTest.cmake`, `new build system`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `cmake_minimum_required()`, `project()`, `include()`, `qtx_wrap_cpp()`, `set()`, `set_property()`, `add_executable()`, `target_link_libraries()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemA.cpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemA.hpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemB.cpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemB.hpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemC.cpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemC.hpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemD.cpp`, `sources/cmake/Tests/QtAutogen/MocSkipSource/qItemD.hpp`. Its main concrete dependencies are the sibling fixture files it configures: `qItemA.cpp`, `qItemA.hpp`, `qItemB.cpp`, `qItemB.hpp`, `qItemC.cpp`, `qItemC.hpp`, `qItemD.cpp`, `qItemD.hpp`. External tool dependencies are CMake itself plus the Qt toolchain and generated-code helpers selected by the test harness.

## Integration Points

The file integrates into the `QtAutogen/MocSkipSource` test lane under `sources/cmake/Tests/QtAutogen/MocSkipSource`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/MocSkipSource/CMakeLists.txt`.

## Risks

The main risk is false confidence in CMake AUTOGEN behavior: small changes to policy defaults, include directory ordering, generated-file names, or target properties can make the test pass for the wrong reason or stop exercising the intended Qt edge case.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/MocSkipSource/CMakeLists.txt`. Relevant signals are configure-time success/failure, expected policy warnings, and whether moc/uic/rcc-related helper steps appear in the build graph as intended.
