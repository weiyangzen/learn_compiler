# Research: sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/CMakeLists.txt

## Purpose

`CMakeLists.txt` is the local build recipe for the `QtAutogen/RerunMocPlugin` fixture set. It assembles the nearby sources into targets, toggles Qt AUTOGEN-related properties, and preserves the exact source-layout conditions that the test is meant to exercise.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `cmake_minimum_required()`, `project()`, `include()`, `if()`, `message()`, `endif()`, `set()`, `configure_file()`, `include_directories()`, `link_libraries()`, `add_library()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleA.cpp`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleA.hpp`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleA.json`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleB.cpp`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleB.hpp`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleC.cpp`. Important literal parameters include `../../AutogenGuiTest.cmake`, `Qt 5 or higher required.`, `A_CUSTOM_MACRO`, `[\n][ \t]*A_CUSTOM_MACRO[ \t\r\n]*\\([^,]+,[ \t\r\n]*\`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `cmake_minimum_required()`, `project()`, `include()`, `if()`, `message()`, `endif()`, `set()`, `configure_file()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleA.cpp`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleA.hpp`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleA.json`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleB.cpp`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleB.hpp`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleC.cpp`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleC.hpp`, `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/StyleD.cpp`. Its main concrete dependencies are the sibling fixture files it configures: `StyleA.cpp`, `StyleA.hpp`, `StyleA.json`, `StyleA_Custom.json`, `StyleB.cpp`, `StyleB.hpp`, `StyleC.cpp`, `StyleC.hpp`. External tool dependencies are CMake itself plus the Qt toolchain and generated-code helpers selected by the test harness.

## Integration Points

The file integrates into the `QtAutogen/RerunMocPlugin` test lane under `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/CMakeLists.txt`.

## Risks

The main risk is false confidence in CMake AUTOGEN behavior: small changes to policy defaults, include directory ordering, generated-file names, or target properties can make the test pass for the wrong reason or stop exercising the intended Qt edge case.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/RerunMocPlugin/MocPlugin/CMakeLists.txt`. Relevant signals are configure-time success/failure, expected policy warnings, and whether moc/uic/rcc-related helper steps appear in the build graph as intended.
