# Research: sources/cmake/Source/QtDialog/QCMake.h

## Purpose
Declares the `QCMake` backend wrapper and the `QCMakeProperty` data model used throughout the Qt GUI.

## Important APIs/Data Structures
- `QCMakeProperty` stores `Key`, `Value`, optional `Strings`, `Help`, `Type`, and `Advanced`, with equality and ordering by key.
- `QCMakePropertyList` is a `QList<QCMakeProperty>`.
- `QCMake` exposes slots for loading cache, selecting directories/presets/toolchains, configure/generate/open, cache mutation, interruption, diagnostics, and preset loading.
- Signals publish cache changes, generator/preset changes, progress, stdout/stderr/error messages, completion events, and open-project capability.

## Control Flow
The header makes the intended threading model clear: GUI code talks to `QCMake` mostly through queued slots and reacts through signals carrying Qt-friendly value types.

## Dependencies
- Includes core CMake headers for presets, diagnostics, and the `cmake` engine.
- Includes Qt meta-object, process-environment, timer, and container types.

## Integration Points
Every major Qt dialog/view in this directory uses either `QCMakeProperty` or `QCMake` directly. The class is the central backend abstraction for the GUI subsystem.

## Risks
Because the header exposes many cross-thread operations, type registration and signal payload stability matter. Changes to `QCMakeProperty` semantics can ripple into models, delegates, presets, and dialogs.

## Test/Build Signals
This header is MOC-processed and heavily compiled against. Any mismatch in signal/slot signatures or metatype declarations breaks the GUI build quickly, which is a strong build-time signal.
