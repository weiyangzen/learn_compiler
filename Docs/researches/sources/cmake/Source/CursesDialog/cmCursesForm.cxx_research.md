# Research: sources/cmake/Source/CursesDialog/cmCursesForm.cxx

## Purpose
Provides shared lifecycle, debug logging, and resize-handling logic for curses forms. It is the common base used by both the main cache editor and the long-message/log display form.

## Important APIs/Data Structures
`cmCursesForm` owns `FORM* Form` and static debug state via `cmsys::ofstream DebugFile` and `bool Debug`. `DebugStart()`, `DebugEnd()`, `LogMessage()`, and `HandleResize()` are the important non-virtual helpers implemented here.

## Control Flow
Construction initializes `Form` to `nullptr`; destruction unposts and frees any posted form. `HandleResize()` tears down and reinitializes curses screen state with `endwin()`/`initscr()`, restores input modes, then rerenders and refreshes the active derived form.

## Dependencies
Uses the bundled form API functions `unpost_form` and `free_form`, curses screen functions, `cmsys::ofstream`, and platform-specific `write` handling on non-Windows builds. It depends on derived classes implementing `Render()` and `UpdateStatusBar()`.

## Integration Points
Both `cmCursesMainForm` and `cmCursesLongMessageForm` inherit this behavior. Widget-level input handlers also call `cmCursesForm::LogMessage()` for optional trace output during interactive editing.

## Risks
`HandleResize()` exits the process if `initscr()` fails, so resize recovery is not exception-safe or recoverable. The static debug file is also global process state, which can make concurrent or nested form usage brittle.

## Test/Build Signals
Build signals include successful linkage against curses and `cmsys`. Runtime signals are visible during terminal resize, debug-log creation in `ccmakelog.txt`, and correct cleanup of posted forms during form destruction.
