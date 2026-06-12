# Research: sources/cmake/Tests/QtAutogen/MocOsMacros/TestClass.hpp

## Purpose

`TestClass.hpp` defines a compact Qt-aware fixture for the `QtAutogen/MocOsMacros` tests. Its purpose is to place Q_OBJECT, Q_SLOTS in a specific header/source arrangement so CMake’s moc scanner can be checked against this exact layout.

## Important APIs and Data Structures

Named types declared or defined here include `TestClass`. Qt autogen-relevant macros appear directly in the file: `Q_OBJECT`, `Q_SLOTS`. The direct header dependency surface is `QObject`, `QtGlobal`, `qplatformdefs.h`.

## Control Flow

The important flow is build-time rather than runtime: the presence of `Q_OBJECT`, `Q_SLOTS` causes CMake’s moc scanner to classify the file and generate companion sources.

## Dependencies

The file includes external or out-of-group headers such as `QObject`, `QtGlobal`, `qplatformdefs.h`. The surrounding build/test contract is declared in `sources/cmake/Tests/QtAutogen/MocOsMacros/CMakeLists.txt`. Qt headers, moc, and sometimes UIC/RCC are implicit dependencies because the tests are probing CMake’s Qt autogen integration.

## Integration Points

The file integrates into the `QtAutogen/MocOsMacros` test lane under `sources/cmake/Tests/QtAutogen/MocOsMacros`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/MocOsMacros/CMakeLists.txt`. It relies on companion fixtures in the same directory, notably `CMakeLists.txt`, `TestClass.cpp`, `main.cpp`.

## Risks

The file is sensitive to AUTOGEN scanning rules. Renaming includes, moving the macro, or changing header/source ownership can alter whether moc sees the class and may invalidate the scenario being tested.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/MocOsMacros/CMakeLists.txt`. For Qt fixtures, the key signal is that moc discovers the macro-bearing type and emits the expected generated source without duplicate or missing includes.
