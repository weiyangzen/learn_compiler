# Research: sources/cmake/Source/CursesDialog/cmCursesDummyWidget.h

## Purpose
Declares the no-op widget type used to satisfy form infrastructure when the UI needs a field but not real editing behavior. It is the lightest `cmCursesWidget` specialization in this subset.

## Important APIs/Data Structures
The class only exposes a constructor and an override of `HandleInput(int&, cmCursesMainForm*, WINDOW*)`. It inherits the base `Field`, `Type`, `Value`, and `Page` members from `cmCursesWidget`.

## Control Flow
There is no control logic in the header itself; it defines the override point that ensures parent-level input handling remains in control. The class participates in normal polymorphic dispatch through the base widget interface.

## Dependencies
Includes `cmCursesStandardIncludes.h` for curses types and `cmCursesWidget.h` for the base abstraction. `cmConfigure.h` is kept for configuration consistency with the rest of CMake sources.

## Integration Points
The header is consumed by `cmCursesMainForm` when constructing an empty-cache composite. Any code that only knows about `cmCursesWidget` can safely store and destroy this derived type.

## Risks
The class has no custom state, so most risk comes from assuming callers never need richer empty-state behavior. If future code starts keying off widget type rather than behavior, `INTERNAL` semantics in the implementation become important.

## Test/Build Signals
Build impact is limited to compilation of the derived widget and its vtable. Runtime verification is manual: the empty form should remain navigable without accidental edit handling.
