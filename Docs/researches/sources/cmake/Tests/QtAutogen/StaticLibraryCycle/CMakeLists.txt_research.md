# Research: sources/cmake/Tests/QtAutogen/StaticLibraryCycle/CMakeLists.txt

## Purpose

`CMakeLists.txt` is the local build recipe for the `QtAutogen/StaticLibraryCycle` fixture set. It assembles the nearby sources into targets, toggles Qt AUTOGEN-related properties, and preserves the exact source-layout conditions that the test is meant to exercise.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `cmake_minimum_required()`, `project()`, `include()`, `set()`, `add_library()`, `target_link_libraries()`, `add_executable()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/a.cpp`, `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/a.h`, `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/b.cpp`, `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/b.h`, `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/c.cpp`, `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/c.h`. Important literal parameters include `../AutogenCoreTest.cmake`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `cmake_minimum_required()`, `project()`, `include()`, `set()`, `add_library()`, `target_link_libraries()`, `add_executable()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/a.cpp`, `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/a.h`, `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/b.cpp`, `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/b.h`, `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/c.cpp`, `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/c.h`, `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/main.cpp`. Its main concrete dependencies are the sibling fixture files it configures: `a.cpp`, `a.h`, `b.cpp`, `b.h`, `c.cpp`, `c.h`, `main.cpp`. External tool dependencies are CMake itself plus the Qt toolchain and generated-code helpers selected by the test harness.

## Integration Points

The file integrates into the `QtAutogen/StaticLibraryCycle` test lane under `sources/cmake/Tests/QtAutogen/StaticLibraryCycle`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/CMakeLists.txt`.

## Risks

The main risk is false confidence in CMake AUTOGEN behavior: small changes to policy defaults, include directory ordering, generated-file names, or target properties can make the test pass for the wrong reason or stop exercising the intended Qt edge case.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/StaticLibraryCycle/CMakeLists.txt`. Relevant signals are configure-time success/failure, expected policy warnings, and whether moc/uic/rcc-related helper steps appear in the build graph as intended.
