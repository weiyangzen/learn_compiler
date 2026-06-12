# Research: sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames/CheckAutogenJson.cmake

## Purpose

`CheckAutogenJson.cmake` is the local build recipe for the `QtAutogen/MocInterfaceMacroNames` fixture set. It assembles the nearby sources into targets, toggles Qt AUTOGEN-related properties, and preserves the exact source-layout conditions that the test is meant to exercise.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `set()`, `function()`, `message()`, `file()`, `string()`, `if()`, `endif()`, `math()`, `foreach()`, `endforeach()`, `endfunction()`, `checkAutoMocMacroNames()`. Important literal parameters include `SHARED_LIB_MACRO`, `INTERFACE_LIB_MACRO`, `STATIC_LIB_MACRO`, `Checking for auto moc macro names in ${FILE_PATH}`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `set()`, `function()`, `message()`, `file()`, `string()`, `if()`, `endif()`, `math()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

Its main concrete dependencies are the sibling fixture files it configures: `CMakeLists.txt`, `CheckExportTargets.cmake`, `dummy.cpp`, `shared_lib.cpp`, `static_lib.cpp`. External tool dependencies are CMake itself plus the Qt toolchain and generated-code helpers selected by the test harness.

## Integration Points

The file integrates into the `QtAutogen/MocInterfaceMacroNames` test lane under `sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames/CMakeLists.txt`.

## Risks

The main risk is false confidence in CMake AUTOGEN behavior: small changes to policy defaults, include directory ordering, generated-file names, or target properties can make the test pass for the wrong reason or stop exercising the intended Qt edge case.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/MocInterfaceMacroNames/CMakeLists.txt`. Relevant signals are configure-time success/failure, expected policy warnings, and whether moc/uic/rcc-related helper steps appear in the build graph as intended.
