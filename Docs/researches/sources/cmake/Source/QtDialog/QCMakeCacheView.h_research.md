# Research: sources/cmake/Source/QtDialog/QCMakeCacheView.h

## Purpose
Declares the cache view widget, backing model, and delegate used to display and edit CMake cache entries in the GUI.

## Important APIs/Data Structures
- `QCMakeCacheView` exposes `cacheModel()`, `showAdvanced()`, `setSearchFilter(...)`, and `setShowAdvanced(...)`.
- `QCMakeCacheModel` defines role IDs (`HelpRole`, `TypeRole`, `AdvancedRole`, `StringsRole`, `GroupRole`) and view types (`FlatView`, `GroupView`).
- `QCMakeCacheModelDelegate` exposes editor creation, event filtering, model updates, and `changes()` tracking.

## Control Flow
The declarations show a layered architecture: view on top, model in the middle, delegate for editing, and proxy models hidden behind the view implementation.

## Dependencies
- Includes Qt tree/model/delegate types plus `QCMake.h` and `QCMakeSizeType.h`.

## Integration Points
Used by `CMakeSetupDialog` as the main editable cache surface and by other dialogs that inspect or summarize pending cache changes.

## Risks
The public API exposes enough stateful behavior that model and delegate changes can easily become source-compatible but behaviorally incompatible. Role numbering also has to stay stable for proxy/delegate code.

## Test/Build Signals
The header is MOC-processed and compiled into the GUI library. Build success plus delegate/editor instantiation coverage are the main immediate signals.
