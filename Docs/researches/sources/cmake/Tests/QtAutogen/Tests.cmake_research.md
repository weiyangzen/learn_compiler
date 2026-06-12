# Research: sources/cmake/Tests/QtAutogen/Tests.cmake

## Purpose

`Tests.cmake` is the local build recipe for the `QtAutogen/Tests.cmake` fixture set. It assembles the nearby sources into targets, toggles Qt AUTOGEN-related properties, and preserves the exact source-layout conditions that the test is meant to exercise.

## Important APIs and Data Structures

The operative surface is the CMake command set used here: `ADD_AUTOGEN_TEST()`, `set()`, `unset()`, `if()`, `endif()`.

## Control Flow

Execution is declarative. CMake evaluates the file top to bottom, expanding `ADD_AUTOGEN_TEST()`, `set()`, `unset()`, `if()`, `endif()` in sequence to configure targets, policies, helper macros, and expected test behavior.

## Dependencies

Its main concrete dependencies are the sibling fixture files it configures: `TestMacros.cmake`. External tool dependencies are CMake itself plus the Qt toolchain and generated-code helpers selected by the test harness.

## Integration Points

The file integrates into the `QtAutogen/Tests.cmake` test lane under `sources/cmake/Tests/QtAutogen`.

## Risks

The main risk is false confidence in CMake AUTOGEN behavior: small changes to policy defaults, include directory ordering, generated-file names, or target properties can make the test pass for the wrong reason or stop exercising the intended Qt edge case.

## Test/Build Signals

Relevant signals are configure-time success/failure, expected policy warnings, and whether moc/uic/rcc-related helper steps appear in the build graph as intended.
