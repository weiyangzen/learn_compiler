# Research: sources/cmake/Tests/QtAutogen/Complex/calwidget.cpp

## Purpose
Provides a minimal compilation or linkage unit for the `Complex` test, pulling in `calwidget.h`, `QCalendarWidget`, `QCheckBox` to validate toolchain behavior.

## Important APIs/Data Structures
- Included headers/modules: `calwidget.h`, `QCalendarWidget`, `QCheckBox`, `QComboBox`, `QDateEdit`, `QGridLayout`, `QGroupBox`, `QLabel`, `QTextCharFormat`, `ui_calwidget.h`
- Notable compile-time symbols referenced: `ISO`, `MMM`, `SIGNAL`, `SLOT`, `UI_CALWIDGET_H`

## Control Flow
- Preprocessor branches are part of the control surface, enabling the test to fail or change behavior based on definitions supplied by CMake.

## Dependencies
- Direct code dependencies: `calwidget.h`, `QCalendarWidget`, `QCheckBox`, `QComboBox`, `QDateEdit`, `QGridLayout`, `QGroupBox`, `QLabel`, `QTextCharFormat`, `ui_calwidget.h`

## Integration Points
- Integrated via a nearby `CMakeLists.txt` target declaration; the surrounding test decides whether this file is compiled, linked, executed, or merely scanned by generator logic.

## Risks
- Because these are mostly harness inputs, regressions often appear as build-system mismatches rather than defects visible from reading the source alone.

## Test/Build Signals
- Compilation/link success under the flags chosen by the surrounding CMake test is the primary build signal.
