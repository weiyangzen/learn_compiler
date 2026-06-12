# Research: sources/cmake/Tests/QtAutogen/Complex/gadget.h

## Purpose
Declares shared interfaces for the surrounding test, including `Gadget`, `Type`.

## Important APIs/Data Structures
- Declared types: `Gadget` (class), `Type` (enum)
- Included headers/modules: `QObject`
- Macros defined locally: `GADGET_H`
- Notable compile-time symbols referenced: `GADGET_H`, `Q_ENUMS`, `Q_GADGET`

## Control Flow
- Preprocessor branches are part of the control surface, enabling the test to fail or change behavior based on definitions supplied by CMake.

## Dependencies
- Direct code dependencies: `QObject`
- Depends on Qt headers and the corresponding autogen/moc pipeline configured by nearby `CMakeLists.txt` files.

## Integration Points
- Integrated via a nearby `CMakeLists.txt` target declaration; the surrounding test decides whether this file is compiled, linked, executed, or merely scanned by generator logic.

## Risks
- Because these are mostly harness inputs, regressions often appear as build-system mismatches rather than defects visible from reading the source alone.

## Test/Build Signals
- Compilation/link success under the flags chosen by the surrounding CMake test is the primary build signal.
