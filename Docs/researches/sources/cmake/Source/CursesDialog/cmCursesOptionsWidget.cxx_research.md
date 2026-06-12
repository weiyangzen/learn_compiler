# Research: sources/cmake/Source/CursesDialog/cmCursesOptionsWidget.cxx

## Purpose
Implements a widget for cycling through a finite list of textual choices. In practice it is used where cache entries behave like enumerations even though the broader UI lacks a dedicated enum cache-entry type.

## Important APIs/Data Structures
State lives in `std::vector<std::string> Options` and `CurrentOption`. The main APIs are `HandleInput(...)`, `AddOption(...)`, `SetOption(...)`, `NextOption()`, and `PreviousOption()`. The constructor sets `Type` to `cmStateEnums::BOOL` as a compatibility hack and configures choice-specific colors.

## Control Flow
On construction the field is made non-static and visually styled. During input handling, Enter and right/left navigation cycle forward or backward through the available options, update the field buffer through `SetValue(...)`, and refresh the curses window.

## Dependencies
Depends on `cmCursesColor`, the base widget class, and `cmStateTypes.h`. It also relies on ncurses key codes and refresh calls rather than the heavier `form_driver` editing path used by string widgets.

## Integration Points
This widget plugs into the same `cmCursesWidget` polymorphic path as all other entry types. The `BOOL` type hack is significant because other code paths inspect widget type to decide whether downcasts to string widgets are safe.

## Risks
The explicit comment documents a brittle workaround: the widget masquerades as `BOOL` to avoid being cast as a string widget elsewhere. Any type-based logic changes in `cmCursesMainForm` or cache-entry composite code can easily break options handling.

## Test/Build Signals
Manual UI testing should confirm that option lists wrap correctly and that Enter/arrow keys cycle values without entering text-edit mode. Build success alone is not enough because the key behavior depends on runtime interaction and the type hack.
