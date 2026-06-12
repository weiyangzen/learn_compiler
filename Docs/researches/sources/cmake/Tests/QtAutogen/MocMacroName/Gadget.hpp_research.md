# Research: sources/cmake/Tests/QtAutogen/MocMacroName/Gadget.hpp

## Purpose

`Gadget.hpp` defines a compact Qt-aware fixture for the `QtAutogen/MocMacroName` tests. Its purpose is to place Q_GADGET, Q_PROPERTY in a specific header/source arrangement so CMake’s moc scanner can be checked against this exact layout.

## Important APIs and Data Structures

Named types declared or defined here include `Gadget`. Visible callable entry points include `getTest()`. Qt autogen-relevant macros appear directly in the file: `Q_GADGET`, `Q_PROPERTY`. The direct header dependency surface is `QMetaType`.

## Control Flow

Control flow is intentionally shallow. The file mainly defines `getTest()`, and those routines serve as test fixtures rather than complex algorithms.

## Dependencies

The file includes external or out-of-group headers such as `QMetaType`. The surrounding build/test contract is declared in `sources/cmake/Tests/QtAutogen/MocMacroName/CMakeLists.txt`. Qt headers, moc, and sometimes UIC/RCC are implicit dependencies because the tests are probing CMake’s Qt autogen integration.

## Integration Points

The file integrates into the `QtAutogen/MocMacroName` test lane under `sources/cmake/Tests/QtAutogen/MocMacroName`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/MocMacroName/CMakeLists.txt`. It relies on companion fixtures in the same directory, notably `CMakeLists.txt`, `CustomMacros.hpp`, `Gadget.cpp`, `Object.cpp`, `Object.hpp`, `Object1Aliased.cpp`.

## Risks

The file is sensitive to AUTOGEN scanning rules. Renaming includes, moving the macro, or changing header/source ownership can alter whether moc sees the class and may invalidate the scenario being tested.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/MocMacroName/CMakeLists.txt`. For Qt fixtures, the key signal is that moc discovers the macro-bearing type and emits the expected generated source without duplicate or missing includes.
