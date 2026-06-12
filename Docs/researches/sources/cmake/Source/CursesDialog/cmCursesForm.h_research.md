# Research: sources/cmake/Source/CursesDialog/cmCursesForm.h

## Purpose
Defines the abstract base interface for all curses forms in `ccmake`. It standardizes rendering, input handling, status-bar updates, resize recovery, error collection hooks, and optional debug logging.

## Important APIs/Data Structures
Key virtuals are `HandleInput()`, `Render(int, int, int, int)`, and `UpdateStatusBar()`. Non-virtual APIs expose `AddError(...)`, static debug helpers, `GetForm()`, `CurrentForm`, and `HandleResize()`, while the protected data member `FORM* Form` stores the active low-level form handle.

## Control Flow
This header defines the contract rather than the execution path. Derived forms are expected to allocate `Form`, render themselves, then drive event loops that can call back into the base for logging or resize handling.

## Dependencies
Depends on `cmsys/FStream.hxx` for debug logging and `cmCursesStandardIncludes.h` for the bundled form/curses types. It is the bridge between C++ UI classes and the C form library.

## Integration Points
`cmCursesMainForm` and `cmCursesLongMessageForm` both subclass it, and `cmCursesStringWidget` expects access to `GetForm()` and parent-form key rendering. The static `CurrentForm` member is used by the overall UI flow to track which form should respond during log/help subdialogs.

## Risks
The global `CurrentForm` model assumes only one active curses form at a time. The ownership model is also manual: derived classes must respect that `Form` is freed in the base destructor and avoid double-free patterns.

## Test/Build Signals
Successful compilation shows the abstract interface matches all subclasses. Runtime checks focus on resize behavior, correct swapping between main and log/help forms, and optional debug tracing.
