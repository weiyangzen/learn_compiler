# Research: sources/cmake/Tests/QtAutogen/RerunUicOnFileChange/UicOnFileChange/mainwindow.h

## Purpose

`mainwindow.h` defines a compact Qt-aware fixture for the `QtAutogen/RerunUicOnFileChange` tests. Its purpose is to place Q_OBJECT in a specific header/source arrangement so CMake’s moc scanner can be checked against this exact layout.

## Important APIs and Data Structures

Named types declared or defined here include `MainWindow`. Visible callable entry points include `MainWindow()`. Qt autogen-relevant macros appear directly in the file: `Q_OBJECT`. The direct header dependency surface is `QObject`, `ui_mainwindow.h`.

## Control Flow

Control flow is intentionally shallow. The file mainly defines `MainWindow()`, and those routines serve as test fixtures rather than complex algorithms.

## Dependencies

The file includes external or out-of-group headers such as `QObject`, `ui_mainwindow.h`. The surrounding build/test contract is declared in `sources/cmake/Tests/QtAutogen/RerunUicOnFileChange/CMakeLists.txt`. Qt headers, moc, and sometimes UIC/RCC are implicit dependencies because the tests are probing CMake’s Qt autogen integration.

## Integration Points

The file integrates into the `QtAutogen/RerunUicOnFileChange` test lane under `sources/cmake/Tests/QtAutogen/RerunUicOnFileChange/UicOnFileChange`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/RerunUicOnFileChange/CMakeLists.txt`. It relies on companion fixtures in the same directory, notably `main.cpp`, `mocwidget.h`.

## Risks

The file is sensitive to AUTOGEN scanning rules. Renaming includes, moving the macro, or changing header/source ownership can alter whether moc sees the class and may invalidate the scenario being tested.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/RerunUicOnFileChange/CMakeLists.txt`. For Qt fixtures, the key signal is that moc discovers the macro-bearing type and emits the expected generated source without duplicate or missing includes.
