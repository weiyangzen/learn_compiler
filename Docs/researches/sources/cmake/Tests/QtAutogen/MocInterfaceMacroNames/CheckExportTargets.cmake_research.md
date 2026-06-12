# Research: sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames/CheckExportTargets.cmake

## Purpose

`CheckExportTargets.cmake` is the local build recipe for the `QtAutogen/MocInterfaceMacroNames` fixture set. It assembles the nearby sources into targets, toggles Qt AUTOGEN-related properties, and preserves the exact source-layout conditions that the test is meant to exercise.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `set()`, `macro()`, `message()`, `file()`, `foreach()`, `if()`, `checkExportTargets()`, `else()`, `string()`, `endif()`, `endforeach()`, `endmacro()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames/shared_lib.cpp`, `sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames/static_lib.cpp`. Important literal parameters include `static_lib`, `shared_lib`, `interface_lib`, `0`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `set()`, `macro()`, `message()`, `file()`, `foreach()`, `if()`, `checkExportTargets()`, `else()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames/shared_lib.cpp`, `sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames/static_lib.cpp`. Its main concrete dependencies are the sibling fixture files it configures: `CMakeLists.txt`, `CheckAutogenJson.cmake`, `dummy.cpp`, `shared_lib.cpp`, `static_lib.cpp`. External tool dependencies are CMake itself plus the Qt toolchain and generated-code helpers selected by the test harness.

## Integration Points

The file integrates into the `QtAutogen/MocInterfaceMacroNames` test lane under `sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames/CMakeLists.txt`.

## Risks

The main risk is false confidence in CMake AUTOGEN behavior: small changes to policy defaults, include directory ordering, generated-file names, or target properties can make the test pass for the wrong reason or stop exercising the intended Qt edge case.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames/CMakeLists.txt`. Relevant signals are configure-time success/failure, expected policy warnings, and whether moc/uic/rcc-related helper steps appear in the build graph as intended.
