# Research: sources/cmake/Tests/CMakeGUI/CMakeGUITest.cxx

## Purpose
This Qt test source supports the `CMakeGUI` test suite by driving dialogs, capturing GUI events, or declaring the interfaces used by those tests.

## Important APIs/Data Structures
Parsed functions include `loopSleep()`, `CMakeGUITest::tryConfigure()`, `CMakeGUITest::tryGenerate()`, `CMakeGUITest::sourceBinaryArgs()`, `CMakeGUITest::sourceBinaryArgs_data()`, `CMakeGUITest::simpleConfigure()`, `CMakeGUITest::simpleConfigure_data()`, `CMakeGUITest::instrumentation()`, `CMakeGUITest::environment()`, `CMakeGUITest::presetArg()`. Included headers/modules are `CMakeGUITest.h`, `QApplication`, `QEventLoop`, `QFile`, `QJsonArray`, `QJsonDocument`, `QJsonObject`, `QMessageBox`, `QSettings`, `QString`. Representative literals are `CMakeGUITest.h`, `CMakeSetupDialog.h`, `CatchShow.h`, `FirstConfigure.h`, `QCMake.h`, `Build directory does not exist`.

## Control Flow
Control flow is event-driven around Qt: test code schedules GUI actions, waits on signals or dialogs, and converts UI state changes into assertions. The runtime logic is still intentionally narrow because the test’s real subject is GUI integration with CMake setup workflows.

## Dependencies
Local dependencies from the listed subset include `CMakeGUITest.cmake`, `CMakeGUITest.h`, `CMakeLists.txt`, `CatchShow.cxx`, `CatchShow.h`, `CatchShowTest.cxx`, `CatchShowTest.h`, `EnvironmentDialogTest.cxx`, `EnvironmentDialogTest.h`. External dependencies are Qt modules, CMake GUI classes such as `CMakeSetupDialog`/`QCMake`, and any MOC-generated code declared by the matching `CMakeLists.txt`.

## Integration Points
Integration points are the CMake targets in the same test directory, generated headers or compile definitions injected by those targets, and any sibling libraries/executables that link against this file.

## Risks
Risk is mostly in the test contract rather than the implementation: if a helper becomes too smart, if signatures drift away from what the CMakeLists expects, or if platform-specific decoration changes, the test may stop isolating the intended behavior.

## Test/Build Signals
Signals are explicit Qt test assertions, successful signal delivery, dialog interception, and the ability to start the GUI test executable from the harness. Breakage usually appears as failed `QVERIFY`/`QCOMPARE` checks, missing widgets, or MOC/link failures.
