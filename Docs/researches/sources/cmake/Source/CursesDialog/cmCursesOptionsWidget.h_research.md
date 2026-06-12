# Research: sources/cmake/Source/CursesDialog/cmCursesOptionsWidget.h

## Purpose
Declares the finite-choice widget used by the curses UI for option lists. It extends the generic widget base with storage and navigation for a set of string alternatives.

## Important APIs/Data Structures
The class exposes `HandleInput(...)`, `SetOption(...)`, `AddOption(...)`, `NextOption()`, and `PreviousOption()`. Protected members `Options` and `CurrentOption` hold the choice set and current index.

## Control Flow
The header defines a widget whose control flow is event-driven rather than edit-mode-based: the current choice changes in response to navigation keys, not typed text. Actual update and refresh behavior is implemented in the corresponding `.cxx`.

## Dependencies
Includes `<string>`, `<vector>`, `cmCursesStandardIncludes.h`, and `cmCursesWidget.h`. It therefore depends on both STL containers and the shared curses field abstraction.

## Integration Points
Higher-level cache-entry construction can instantiate this widget anywhere an option list is needed. Parent forms interact with it only through the base `HandleInput()`/value interface, making the dedicated class a local specialization.

## Risks
The absence of a first-class option cache-entry type is visible in the implementation and makes this header part of a workaround-driven design. Future consumers may assume string or bool semantics unless they explicitly preserve this separate class.

## Test/Build Signals
The key build signal is successful compilation of the virtual override surface. Runtime checks should exercise adding choices, selecting an initial option, and cycling in both directions.
