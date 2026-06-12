# Research: sources/cmake/Tests/RunCMake/Autogen_1/SkipLinting.h

## Purpose

`SkipLinting.h` defines a compact Qt-aware fixture for the `RunCMake/Autogen_1` tests. Its purpose is to place Q_OBJECT in a specific header/source arrangement so CMake’s moc scanner can be checked against this exact layout.

## Important APIs and Data Structures

Named types declared or defined here include `SkipMe`. Qt autogen-relevant macros appear directly in the file: `Q_OBJECT`. The direct header dependency surface is `QObject`.

## Control Flow

The important flow is build-time rather than runtime: the presence of `Q_OBJECT` causes CMake’s moc scanner to classify the file and generate companion sources.

## Dependencies

The file includes external or out-of-group headers such as `QObject`. The surrounding build/test contract is declared in `sources/cmake/Tests/RunCMake/Autogen_1/CMakeLists.txt`. Execution expectations are orchestrated by `sources/cmake/Tests/RunCMake/Autogen_1/RunCMakeTest.cmake`. Qt headers, moc, and sometimes UIC/RCC are implicit dependencies because the tests are probing CMake’s Qt autogen integration.

## Integration Points

The file integrates into the `RunCMake/Autogen_1` test lane under `sources/cmake/Tests/RunCMake/Autogen_1`. It is wired into configuration by `sources/cmake/Tests/RunCMake/Autogen_1/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/Autogen_1/RunCMakeTest.cmake`. It relies on companion fixtures in the same directory, notably `AutogenDuplicateDependency.cmake`, `AutogenSkipLinting-build-stderr.txt`, `AutogenSkipLinting.cmake`, `AutogenUseSystemIncludeCommon.cmake`, `AutogenUseSystemIncludeOff.cmake`, `AutogenUseSystemIncludeOn.cmake`.

## Risks

The file is sensitive to AUTOGEN scanning rules. Renaming includes, moving the macro, or changing header/source ownership can alter whether moc sees the class and may invalidate the scenario being tested.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/Autogen_1/RunCMakeTest.cmake`. For Qt fixtures, the key signal is that moc discovers the macro-bearing type and emits the expected generated source without duplicate or missing includes.
