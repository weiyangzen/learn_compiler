# Research: sources/cmake/Tests/QtAutogen/UicNoGui/MocOnly/main.cpp

## Purpose

`main.cpp` is the executable entry point for the `QtAutogen/UicNoGui` fixture. It touches the nearby classes and generated-code paths so the build system must run the relevant moc, uic, or rcc logic and then link a runnable test binary.

## Important APIs and Data Structures

Named types declared or defined here include `LocalObject`. Visible callable entry points include `LocalObject()`, `mocOnly()`. Qt autogen-relevant macros appear directly in the file: `Q_OBJECT`. The direct header dependency surface is `QObject`, `main.moc`.

## Control Flow

Control flow is intentionally shallow. The file mainly defines `LocalObject()`, `mocOnly()`, and those routines serve as test fixtures rather than complex algorithms.

## Dependencies

The file includes external or out-of-group headers such as `QObject`, `main.moc`. The surrounding build/test contract is declared in `sources/cmake/Tests/QtAutogen/UicNoGui/MocOnly/CMakeLists.txt`. Qt headers, moc, and sometimes UIC/RCC are implicit dependencies because the tests are probing CMake’s Qt autogen integration.

## Integration Points

The file integrates into the `QtAutogen/UicNoGui` test lane under `sources/cmake/Tests/QtAutogen/UicNoGui/MocOnly`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/UicNoGui/MocOnly/CMakeLists.txt`. It relies on companion fixtures in the same directory, notably `CMakeLists.txt`.

## Risks

The file is sensitive to AUTOGEN scanning rules. Renaming includes, moving the macro, or changing header/source ownership can alter whether moc sees the class and may invalidate the scenario being tested.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/UicNoGui/MocOnly/CMakeLists.txt`. For Qt fixtures, the key signal is that moc discovers the macro-bearing type and emits the expected generated source without duplicate or missing includes.
