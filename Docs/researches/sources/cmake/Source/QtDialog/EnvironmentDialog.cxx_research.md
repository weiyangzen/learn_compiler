# Research: sources/cmake/Source/QtDialog/EnvironmentDialog.cxx

## Purpose
Implements the environment editor dialog used by `cmake-gui` to inspect, add, filter, and remove environment variables passed to configure/generate.

## Important APIs/Data Structures
- `EnvironmentItemModel` stores name/value rows and can materialize them back into a `QProcessEnvironment`.
- `EnvironmentSearchFilter` filters rows by environment-variable name.
- `EnvironmentDialog` wires the model and filter into the tree view and provides `addEntry`, `removeSelectedEntries`, and `selectionChanged`.

## Control Flow
The model constructor clears headers and appends every variable from the input environment. Duplicate inserts replace existing values rather than creating a second row. The dialog constructor configures the tree view, installs filtering behavior through `QtCMake::setSearchFilter`, and enables or disables removal based on selection. `addEntry()` builds a small modal subdialog on the fly, validates non-empty and unique names, then inserts the variable into the model.

## Dependencies
- Depends on Qt item/model/dialog classes and `QCMakeWidgets.h` for shared search-filter helpers.

## Integration Points
Opened from `CMakeSetupDialog::editEnvironment()`. The dialog returns a full `QProcessEnvironment` snapshot that is pushed into `QCMake`.

## Risks
The duplicate-name check in `addEntry()` iterates the filtered model shown in the view, which works here but couples validation to proxy-model behavior. The dialog also rebuilds the add-entry UI imperatively instead of from a `.ui` file, so validation and layout changes are easy to miss.

## Test/Build Signals
Built into `CMakeGUILib`. Useful coverage includes add/remove/update semantics, duplicate rejection, proxy filtering, and round-tripping to `QProcessEnvironment`.
