# Research: sources/cmake/Source/CursesDialog/cmCursesPathWidget.h

## Purpose
Declares the path-editing widget that extends the generic string widget with filesystem-aware completion behavior. It is the shared base for directory and file path entry widgets.

## Important APIs/Data Structures
The override surface consists of `OnTab(...)`, `OnReturn(...)`, and `OnType(...)`. Additional protected state `LastString`, `LastGlob`, `Cycle`, and `CurrentIndex` tracks completion-session history across keystrokes.

## Control Flow
The header describes a string-widget subclass that intercepts Tab and typing events to layer path semantics on top of ordinary text editing. Enter handling remains overridable so path widgets can preserve the parent string-widget edit-mode transitions.

## Dependencies
Includes `cmCursesStringWidget.h`, so it inherits the full edit-mode implementation and form-driver-based text movement logic. It is also coupled to curses window/form types through the inherited virtual signatures.

## Integration Points
Higher-level cache-entry creation can use this class directly for directory paths or subclass it further for file paths. The main form treats it as a `cmCursesWidget`, while widget internals rely on `cmCursesMainForm` for the active `FORM*`.

## Risks
Completion correctness depends on keeping the extra cycling state coherent with the field buffer after edits, cancels, and navigation. Any change to string-widget edit flow can therefore affect path completion subtly.

## Test/Build Signals
Compilation validates the inheritance and override surface. Interactive path-entry scenarios are the main runtime signal, especially repeated completion and navigation out of edit mode.
