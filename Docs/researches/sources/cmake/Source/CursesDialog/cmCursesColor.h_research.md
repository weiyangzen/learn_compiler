# Research: sources/cmake/Source/CursesDialog/cmCursesColor.h

## Purpose
Declares the small color policy wrapper used by the curses UI. It centralizes symbolic color-pair IDs so widgets can ask for semantic roles instead of hard-coding ncurses pair numbers.

## Important APIs/Data Structures
`cmCursesColor::Color` defines the palette slots `BoolOff`, `BoolOn`, `String`, `Path`, and `Choice`. `HasColors()`, `InitColors()`, and protected `GetColor(char id, short fallback)` form the public contract for runtime color setup.

## Control Flow
This header has no executable flow; it establishes the enum and static entry points consumed during widget construction and global curses initialization. Runtime decisions are deferred to the implementation and callers such as string, path, and options widgets.

## Dependencies
The file is intentionally minimal and only relies on standard class declaration syntax. It is coupled logically to ncurses color-pair support even though the curses headers are not included here.

## Integration Points
Editable widgets use the enum values with `COLOR_PAIR(...)` to choose foreground/background attributes. Any implementation change here affects how the whole `CursesDialog` layer maps semantic states to terminal colors.

## Risks
The enum values implicitly reserve color pair `0` as the terminal default, so renumbering can silently break widget styling. The protected `GetColor` API also suggests dependence on external color IDs or environment configuration that must stay stable.

## Test/Build Signals
There are no direct tests or build rules in this file. Practical validation comes from building `CursesDialog` and manually confirming that widgets receive distinct color pairs when curses color support is available.
