# Research: sources/cmake/Source/QtDialog/AddCacheEntry.cxx

## Purpose
Implements the widget used by `cmake-gui` to add a new cache entry with type-aware editing and name completion.

## Important APIs/Data Structures
- Static arrays `TypeStrings` and `Types` map UI type choices to `QCMakeProperty::PropertyType`.
- Constructor `AddCacheEntry(...)` builds the stacked editor set: `QCheckBox`, `QCMakePathEditor`, `QCMakeFilePathEditor`, and `QLineEdit`.
- Accessors `name`, `value`, `description`, `type`, and `typeString` expose the pending entry.
- Slot `onCompletionActivated(...)` auto-selects the cached type for a known variable name.

## Control Flow
Construction wires up the generated UI, populates the type combo box, creates the per-type editor widgets, sets tab order, and attaches a completer backed by prior variable names. `value()` inspects the active stacked widget to return either text or boolean state. Completion activation looks up the selected variable in the saved name/type lists and adjusts the type combo box accordingly.

## Dependencies
- Includes `AddCacheEntry.h`, `QCompleter`, `QMetaProperty`, and `QCMakeSizeType.h`.
- Uses editor widgets from `QCMakeWidgets`.

## Integration Points
Instantiated by `CMakeSetupDialog::addCacheEntry()`, which inserts the returned values into `QCMakeCacheModel` and updates the persistent completion history.

## Risks
The type editor set is fixed to four cache kinds, so additional CMake cache types would need explicit UI support. The completer assumes the saved name/type lists remain aligned by index.

## Test/Build Signals
Built into `CMakeGUILib` by `Source/QtDialog/CMakeLists.txt`. UI regression coverage should verify type switching, bool vs string value extraction, and completion-driven type restoration.
