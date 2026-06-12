# Research: sources/cmake/Source/CursesDialog/cmCursesWidget.h

## Purpose
Defines the abstract base widget abstraction for the curses UI. It wraps a form `FIELD*`, stores the widget’s semantic type and page assignment, and exposes the virtual input-handling hook used by the main form.

## Important APIs/Data Structures
Core APIs are pure virtual `HandleInput(...)`, virtual `Move(...)`, `SetValue(...)`, `GetValue()`, `GetType()`, `PrintKeys()`, `SetPage(...)`, and `GetPage()`. Protected data members are `cmStateEnums::CacheEntryType Type`, `std::string Value`, `FIELD* Field`, and `int Page`.

## Control Flow
The interface establishes a two-level control model: the main form owns navigation and delegates to the current widget, while each widget can optionally consume input and render widget-specific key help. Value updates are expected to synchronize both logical state and the field buffer.

## Dependencies
Includes `cmCursesStandardIncludes.h` for `FIELD`/`WINDOW`, `cmStateTypes.h` for cache-entry typing, and `<string>`. It forward-declares `cmCursesMainForm` because widget input handlers collaborate with the parent form.

## Integration Points
All concrete widgets subclass this type, and `cmCursesMainForm` is declared as a friend to access protected members directly when assembling field arrays. The base class is the main C++ layer bridging curses fields and CMake cache-entry semantics.

## Risks
The friend relationship and exposed protected `Field` pointer make the abstraction intentionally thin, so invariants are enforced socially rather than mechanically. Type-based behavior elsewhere in the UI also means incorrect `Type` assignment can cascade into invalid casts or wrong edit semantics.

## Test/Build Signals
Build validation is broad because most `CursesDialog` compilation depends on this interface. Runtime checks focus on consistent value retrieval, page reporting, and successful dispatch from raw form fields back into widget objects.
