# Research: sources/cmake/Source/CursesDialog/cmCursesLongMessageForm.h

## Purpose
Declares the modal long-message form that displays multi-line help text and process output in the curses interface. It extends the generic form base with message-buffer management and optional auto-scroll behavior.

## Important APIs/Data Structures
The `ScrollBehavior` enum selects `NoScroll` or `ScrollDown`. The class exposes a constructor, `UpdateContent(...)`, overrides for `HandleInput()`, `Render(...)`, and `UpdateStatusBar()`, plus helper methods `PrintKeys()` and protected `DrawMessage(...)`. State is stored in `Messages`, `Title`, `Scrolling`, and `FIELD* Fields[2]`.

## Control Flow
The header defines a modal form contract: allocate and render a message field, optionally append streamed output, then process input until the caller regains control. `MAX_CONTENT_SIZE` makes the content buffer bounded even when live output is appended.

## Dependencies
Depends on `cmCursesForm.h` for the base lifecycle and `cmCursesStandardIncludes.h` for form/curses types. It is therefore coupled to both the C++ UI framework and the bundled form library.

## Integration Points
Used by `cmCursesMainForm` for help dialogs, configure/generate logs, and progress screens. The interface is also suitable for any other future modal text viewer inside the curses frontend.

## Risks
The single-field design means all rendering and scrolling happen through one dynamic form field, so very large or pathological output can stress the buffer limit. The small fixed `Fields[2]` array also relies on the invariant that only one real field plus terminator is ever needed.

## Test/Build Signals
Compilation should confirm the class fits the `cmCursesForm` abstract interface. Runtime checks should cover normal and auto-scroll modes, incremental update behavior, and toolbar/status-bar redraws.
