# Research: sources/cmake/Source/CursesDialog/cmCursesLongMessageForm.cxx

## Purpose
Implements the full-screen read-only form used for help text, configure/generate logs, and live progress output. It gives `ccmake` a scrollable message viewer separate from the editable cache grid.

## Important APIs/Data Structures
The class stores `Messages`, `Title`, `Scrolling`, and a two-slot `FIELD* Fields[2]` array terminated with `nullptr` for `new_form()`. Core methods are `UpdateContent(...)`, `Render(...)`, `DrawMessage(...)`, `PrintKeys()`, `UpdateStatusBar()`, and `HandleInput()`.

## Control Flow
`Render()` frees prior form state, allocates a single large dynamic field sized to the terminal minus toolbar rows, posts a form, then streams the message into the field. `HandleInput()` runs a modal loop handling exit, line scroll, and page scroll commands while refreshing the title and version bars.

## Dependencies
Uses curses/form primitives such as `new_field`, `new_form`, `post_form`, `form_driver`, `getch`, and screen refresh routines. It also depends on `cmJoin` for concatenating messages, `cmVersion` for status-bar display, and `cmCursesMainForm` constants for shared layout limits.

## Integration Points
`cmCursesMainForm` constructs this form for help, log display, and live configure/generate output. `DisplayOutputs()` can keep one instance alive and update it incrementally via `UpdateContent()`.

## Risks
The field size is tied directly to terminal geometry and uses a hard `MAX_CONTENT_SIZE`, so very large output is truncated. Memory and field cleanup are partly manual, and the destructor only frees `Fields[0]`, relying on base-class cleanup for the form, which is safe but tightly coupled to the exact allocation pattern.

## Test/Build Signals
Manual runtime testing should verify scrolling, incremental log updates, resize recovery through the base class, and correct exit on `e` or `o`. Build success requires the bundled form driver requests used here, especially scrolling and cursor-positioning operations.
