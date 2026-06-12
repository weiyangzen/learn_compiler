# Research: sources/cmake/Tests/QtAutogen/MocMacroName/CMakeLists.txt

## Purpose

`CMakeLists.txt` is the local build recipe for the `QtAutogen/MocMacroName` fixture set. It assembles the nearby sources into targets, toggles Qt AUTOGEN-related properties, and preserves the exact source-layout conditions that the test is meant to exercise.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `cmake_minimum_required()`, `project()`, `include()`, `list()`, `add_executable()`, `set_property()`, `target_link_libraries()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/QtAutogen/MocMacroName/Gadget.cpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Gadget.hpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Object.cpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Object.hpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Object1Aliased.cpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Object1Aliased.hpp`. Important literal parameters include `../AutogenCoreTest.cmake`, `QO1_ALIAS`, `QO2_ALIAS`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `cmake_minimum_required()`, `project()`, `include()`, `list()`, `add_executable()`, `set_property()`, `target_link_libraries()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/QtAutogen/MocMacroName/Gadget.cpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Gadget.hpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Object.cpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Object.hpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Object1Aliased.cpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Object1Aliased.hpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Object2Aliased.cpp`, `sources/cmake/Tests/QtAutogen/MocMacroName/Object2Aliased.hpp`. Its main concrete dependencies are the sibling fixture files it configures: `CustomMacros.hpp`, `Gadget.cpp`, `Gadget.hpp`, `Object.cpp`, `Object.hpp`, `Object1Aliased.cpp`, `Object1Aliased.hpp`, `Object2Aliased.cpp`. External tool dependencies are CMake itself plus the Qt toolchain and generated-code helpers selected by the test harness.

## Integration Points

The file integrates into the `QtAutogen/MocMacroName` test lane under `sources/cmake/Tests/QtAutogen/MocMacroName`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/MocMacroName/CMakeLists.txt`.

## Risks

The main risk is false confidence in CMake AUTOGEN behavior: small changes to policy defaults, include directory ordering, generated-file names, or target properties can make the test pass for the wrong reason or stop exercising the intended Qt edge case.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/MocMacroName/CMakeLists.txt`. Relevant signals are configure-time success/failure, expected policy warnings, and whether moc/uic/rcc-related helper steps appear in the build graph as intended.
