# Research: sources/cmake/Source/CursesDialog/cmCursesLabelWidget.h

## Purpose
Declares the static-text widget class used to display cache keys or section labels in the curses form layout. It provides a dedicated type for non-editable fields while still fitting the `cmCursesWidget` polymorphic interface.

## Important APIs/Data Structures
The class exposes a constructor that accepts size, position, and label text, a virtual destructor, and an override of `HandleInput(...)`. All low-level state, including the curses `FIELD*`, comes from `cmCursesWidget`.

## Control Flow
The header itself contains no runtime logic; it defines the interface that the implementation uses to disable editing and reject input. Parent forms can still store it as a `cmCursesWidget` and use inherited value access.

## Dependencies
Includes `<string>`, `cmCursesStandardIncludes.h`, and `cmCursesWidget.h`. The interface therefore depends on both the C++ string type and the curses/form field abstraction.

## Integration Points
This type is instantiated by higher-level cache-entry composites and then consumed by `cmCursesMainForm` for layout and status-bar derivation. The derived class lets the UI separate label behavior from editable field behavior cleanly.

## Risks
The class assumes the base widget buffer API is safe for static text and that callers never expect label widgets to process keys. Its usefulness also depends on the main form preserving the invariant that labels are paired with real entry fields.

## Test/Build Signals
Build validation is mostly inheritance and vtable correctness. Runtime checks are manual and should confirm that labels render and remain non-interactive across navigation and resize events.
