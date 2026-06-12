# Research: sources/cmake/Tests/QtAutogen/TestMacros.cmake

## Purpose

`TestMacros.cmake` is the local build recipe for the `QtAutogen/TestMacros.cmake` fixture set. It assembles the nearby sources into targets, toggles Qt AUTOGEN-related properties, and preserves the exact source-layout conditions that the test is meant to exercise.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `set()`, `if()`, `list()`, `else()`, `endif()`, `get_filename_component()`, `macro()`, `add_test()`, `set_tests_properties()`, `unset()`, `endmacro()`, `string()`. Local integration is expressed through referenced sibling inputs such as `sources/cmake/Tests/QtAutogen/Tests.cmake`. Important literal parameters include `-DQT_TEST_VERSION=${QT_TEST_VERSION}`, `-DCMAKE_BUILD_TYPE=$<CONFIGURATION>`, `-DCMAKE_AUTOGEN_VERBOSE=1`, `${Qt${QT_TEST_VERSION}Core_DIR}`, which shape the specific test configuration.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `set()`, `if()`, `list()`, `else()`, `endif()`, `get_filename_component()`, `macro()`, `add_test()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

The script refers directly to nearby assigned inputs such as `sources/cmake/Tests/QtAutogen/Tests.cmake`. Its main concrete dependencies are the sibling fixture files it configures: `Tests.cmake`. External tool dependencies are CMake itself plus the Qt toolchain and generated-code helpers selected by the test harness.

## Integration Points

The file integrates into the `QtAutogen/TestMacros.cmake` test lane under `sources/cmake/Tests/QtAutogen`.

## Risks

The main risk is false confidence in CMake AUTOGEN behavior: small changes to policy defaults, include directory ordering, generated-file names, or target properties can make the test pass for the wrong reason or stop exercising the intended Qt edge case.

## Test/Build Signals

Relevant signals are configure-time success/failure, expected policy warnings, and whether moc/uic/rcc-related helper steps appear in the build graph as intended.
