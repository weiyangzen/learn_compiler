# Research: sources/cmake/Source/QtDialog/CMakeSetupDialog.h

## Purpose
Declares the main `cmake-gui` window class and the helper worker-thread wrapper that hosts `QCMake`.

## Important APIs/Data Structures
- `CMakeSetupDialog` inherits `QMainWindow` plus generated `Ui::CMakeSetupDialog`.
- Public slots expose startup setters for source, binary, deferred preset, and preset/binary interaction state.
- Protected slots cover initialization, configure/generate/open actions, output helpers, cache editing, search, environment editing, and state management.
- Member data tracks worker thread, state enum, cache modification flags, deferred preset state, output formatting, recent variable/search history, and progress scaling.
- `QCMakeThread` derives from `QThread` and publishes `cmakeInitialized()`.

## Control Flow
The header encodes the GUI state machine and the surface area that the implementation file fills in. It makes clear that configuration/generation are asynchronous operations mediated through a worker thread and local event loop.

## Dependencies
- Includes Qt main-window/thread/event-loop types.
- Includes `QCMake.h`, `QCMakePreset.h`, and `ui_CMakeSetupDialog.h`.

## Integration Points
This is the central declaration consumed by `CMakeSetup.cxx`, `CMakeGUIExec.cxx`, and the implementation file. It also exposes enough slots for Qt signal connections across the rest of the GUI.

## Risks
The class is large and highly stateful, which raises maintenance cost. Adding new UI behaviors often means touching this declaration, the `.ui` file, and the implementation in lockstep.

## Test/Build Signals
The header is both compiled and MOC-processed via `Source/QtDialog/CMakeLists.txt`, which signals extensive signal/slot use. Build failures here often indicate mismatches between declarations, generated UI, and implementation.
