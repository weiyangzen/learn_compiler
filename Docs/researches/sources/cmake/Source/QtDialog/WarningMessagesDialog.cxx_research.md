# Research: sources/cmake/Source/QtDialog/WarningMessagesDialog.cxx

## Purpose
Implements the dialog that lets users map CMake diagnostic categories to ignore/warn/error actions.

## Important APIs/Data Structures
- Stores a `QCMake* cmakeInstance` and `std::map<unsigned, QButtonGroup*> buttons`.
- `setInitialValues()` builds a category tree from `cmDiagnostics::CategoryInfo`.
- `setupSignals()` wires acceptance to `doAccept()`.
- `doAccept()` pushes selected actions back into `QCMake`.

## Control Flow
Construction initializes the UI, populates a hierarchical tree of diagnostic categories, and creates three exclusive tool buttons per category. Initial checked state comes from `QCMake::getDiagnosticAction(...)`. On accept, the dialog iterates all stored button groups and calls `QCMake::setDiagnosticAction(...)` for each category.

## Dependencies
- Uses `cmDiagnostics`, `QCMake`, Qt tree widgets, button groups, and `QCMakeSizeType.h`.

## Integration Points
Launched from the Options menu in `CMakeSetupDialog`. It modifies diagnostics on the backend `QCMake` snapshot rather than directly editing cache entries.

## Risks
The dialog mirrors the category hierarchy manually from `cmDiagnostics`, so changes in diagnostic taxonomy or parent relationships require UI updates here too. Only accepted dialogs apply changes.

## Test/Build Signals
Built into `CMakeGUILib`. Useful tests include category-tree construction, initial action reflection, and propagation of changed actions into `QCMake`.
