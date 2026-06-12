# Research: sources/cmake/Source/QtDialog/AddCacheEntry.h

## Purpose
Declares the `AddCacheEntry` widget used to gather a new cache variable from the user.

## Important APIs/Data Structures
- `AddCacheEntry` inherits both `QWidget` and generated `Ui::AddCacheEntry`.
- Public API exposes `name()`, `value()`, `description()`, `type()`, and `typeString()`.
- Stores references to `VarNames` and `VarTypes`, which back completion and type inference.
- Declares private slot `onCompletionActivated(...)`.

## Control Flow
The header defines the contract rather than behavior: callers construct the widget with existing variable names/types, then query it after the dialog is accepted.

## Dependencies
- Includes Qt widget types, `QCMake.h` for `QCMakeProperty::PropertyType`, and `ui_AddCacheEntry.h`.

## Integration Points
Used by `CMakeSetupDialog` inside the “Add Cache Entry” dialog and paired with `AddCacheEntry.cxx` for implementation.

## Risks
The class stores the completion/type lists by reference, so callers must keep those lists alive for the widget lifetime.

## Test/Build Signals
This header is listed in both the `CMakeGUILib` sources and MOC sources in `Source/QtDialog/CMakeLists.txt`, confirming it participates in Qt code generation and the GUI library build.
