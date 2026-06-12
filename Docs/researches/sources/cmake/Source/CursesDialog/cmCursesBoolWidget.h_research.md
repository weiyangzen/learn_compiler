# Research: sources/cmake/Source/CursesDialog/cmCursesBoolWidget.h

## Purpose
Declares the boolean widget specialization used by the curses UI.

## Important APIs/Data Structures
- It inherits from `cmCursesWidget` and exposes a focused API: constructor, `HandleInput`, `SetValueAsBool`, and `GetValueAsBool`.
- Copy operations are deleted so widget instances remain tied to their curses field resources.

## Control Flow
- The surrounding form code instantiates this widget for boolean cache entries, then drives it through the generic `cmCursesWidget` interface plus the bool-specific helpers when needed.

## Dependencies
- Depends on `cmCursesStandardIncludes.h` and the base widget class.

## Integration Points
- Integrated into `cmCursesCacheEntryComposite` and the broader curses form hierarchy as the typed representation of a BOOL cache entry.

## Risks
- The narrow interface is simple, but the implementation still has to honor the base widget contract and curses resource management expectations.

## Test/Build Signals
- Signal is whether boolean cache entries behave distinctly and correctly in the `ccmake` UI.
