# Research: sources/cmake/Source/QtDialog/CMakeGUIExec.cxx

## Purpose
Provides the platform-neutral Qt event-loop entry points used by `cmake-gui`.

## Important APIs/Data Structures
- `SetupDefaultQSettings()` is currently an empty customization hook.
- `CMakeGUIExec(CMakeSetupDialog*)` returns `QApplication::exec()`.

## Control Flow
There is no real branching here. Startup code in `CMakeSetup.cxx` calls these helpers after constructing the main dialog.

## Dependencies
- Includes `<QApplication>`.
- Forward-declares `CMakeSetupDialog`.

## Integration Points
This file is linked into the `cmake-gui` executable and isolates the actual event loop call from the larger startup path in `CMakeSetup.cxx`.

## Risks
Because `SetupDefaultQSettings()` is empty, any platform-specific QSettings defaults must be supplied elsewhere. The file is intentionally tiny, so changes tend to have broad startup impact despite low complexity.

## Test/Build Signals
Built as the executable source for `cmake-gui` in `Source/QtDialog/CMakeLists.txt`. Successful application startup is the only meaningful signal.
