# Research: sources/cmake/Tests/QtAutogen/MocOnly/CMakeLists.txt

## Purpose

`CMakeLists.txt` is the local build recipe for the `QtAutogen/MocOnly` fixture set. It assembles the nearby sources into targets, toggles Qt AUTOGEN-related properties, and preserves the exact source-layout conditions that the test is meant to exercise.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `cmake_minimum_required()`, `project()`, `include()`, `add_executable()`, `if()`, `target_sources()`, `target_compile_definitions()`, `endif()`, `set_property()`, `target_link_libraries()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/QtAutogen/MocOnly/CfgDebug.cpp`, `sources/cmake/Tests/QtAutogen/MocOnly/CfgDebug.hpp`, `sources/cmake/Tests/QtAutogen/MocOnly/CfgOther.cpp`, `sources/cmake/Tests/QtAutogen/MocOnly/CfgOther.hpp`, `sources/cmake/Tests/QtAutogen/MocOnly/IncA.cpp`, `sources/cmake/Tests/QtAutogen/MocOnly/IncA.hpp`. Important literal parameters include `../AutogenCoreTest.cmake`, `$<$<CONFIG:Debug>:${CMAKE_CURRENT_SOURCE_DIR}/CfgDebug.cpp>`, `$<$<NOT:$<CONFIG:Debug>>:${CMAKE_CURRENT_SOURCE_DIR}/CfgOther.cpp>`, `$<$<CONFIG:Debug>:HAVE_CFG_DEBUG>`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `cmake_minimum_required()`, `project()`, `include()`, `add_executable()`, `if()`, `target_sources()`, `target_compile_definitions()`, `endif()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/QtAutogen/MocOnly/CfgDebug.cpp`, `sources/cmake/Tests/QtAutogen/MocOnly/CfgDebug.hpp`, `sources/cmake/Tests/QtAutogen/MocOnly/CfgOther.cpp`, `sources/cmake/Tests/QtAutogen/MocOnly/CfgOther.hpp`, `sources/cmake/Tests/QtAutogen/MocOnly/IncA.cpp`, `sources/cmake/Tests/QtAutogen/MocOnly/IncA.hpp`, `sources/cmake/Tests/QtAutogen/MocOnly/IncB.cpp`, `sources/cmake/Tests/QtAutogen/MocOnly/IncB.hpp`. Its main concrete dependencies are the sibling fixture files it configures: `CfgDebug.cpp`, `CfgDebug.hpp`, `CfgOther.cpp`, `CfgOther.hpp`, `IncA.cpp`, `IncA.hpp`, `IncB.cpp`, `IncB.hpp`. External tool dependencies are CMake itself plus the Qt toolchain and generated-code helpers selected by the test harness.

## Integration Points

The file integrates into the `QtAutogen/MocOnly` test lane under `sources/cmake/Tests/QtAutogen/MocOnly`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/MocOnly/CMakeLists.txt`.

## Risks

The main risk is false confidence in CMake AUTOGEN behavior: small changes to policy defaults, include directory ordering, generated-file names, or target properties can make the test pass for the wrong reason or stop exercising the intended Qt edge case.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/MocOnly/CMakeLists.txt`. Relevant signals are configure-time success/failure, expected policy warnings, and whether moc/uic/rcc-related helper steps appear in the build graph as intended.
