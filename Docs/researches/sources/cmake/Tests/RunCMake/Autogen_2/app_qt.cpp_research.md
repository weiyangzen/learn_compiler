# Research: sources/cmake/Tests/RunCMake/Autogen_2/app_qt.cpp

## Purpose

`app_qt.cpp` defines a compact Qt-aware fixture for the `RunCMake/Autogen_2` tests. Its purpose is to place Q_OBJECT, Q_SIGNALS in a specific header/source arrangement so CMake’s moc scanner can be checked against this exact layout.

## Important APIs and Data Structures

Named types declared or defined here include `Mango`. Qt autogen-relevant macros appear directly in the file: `Q_OBJECT`, `Q_SIGNALS`. The direct header dependency surface is `QObject`, `app_qt.moc`.

## Control Flow

The important flow is build-time rather than runtime: the presence of `Q_OBJECT`, `Q_SIGNALS` causes CMake’s moc scanner to classify the file and generate companion sources.

## Dependencies

The file includes external or out-of-group headers such as `QObject`, `app_qt.moc`. The surrounding build/test contract is declared in `sources/cmake/Tests/RunCMake/Autogen_2/CMakeLists.txt`. Execution expectations are orchestrated by `sources/cmake/Tests/RunCMake/Autogen_2/RunCMakeTest.cmake`. Qt headers, moc, and sometimes UIC/RCC are implicit dependencies because the tests are probing CMake’s Qt autogen integration.

## Integration Points

The file integrates into the `RunCMake/Autogen_2` test lane under `sources/cmake/Tests/RunCMake/Autogen_2`. It is wired into configuration by `sources/cmake/Tests/RunCMake/Autogen_2/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/Autogen_2/RunCMakeTest.cmake`. It relies on companion fixtures in the same directory, notably `CMakeLists.txt`, `MyWindow.cpp`, `MyWindow.h`, `QtAutoMocDeps-stderr.txt`, `QtAutoMocDeps.cmake`, `RunCMakeTest.cmake`.

## Risks

The file is sensitive to AUTOGEN scanning rules. Renaming includes, moving the macro, or changing header/source ownership can alter whether moc sees the class and may invalidate the scenario being tested.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/Autogen_2/RunCMakeTest.cmake`. For Qt fixtures, the key signal is that moc discovers the macro-bearing type and emits the expected generated source without duplicate or missing includes.
