# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/getstr.c

## Purpose
Builds line-oriented string input on top of `wgetch()`, with local echo/editing behavior for erase, kill-line, and kill-word controls. It is the higher-level string input layer above the raw key-reading code.

## Important APIs/Data Structures
Primary APIs are `wgetnstr()` and `wgetn_wstr()`, plus unbounded and move-based wrappers. The implementation depends on `SP->cbreak`, `SP->echo`, `win->_nodelay`, cursor position, and constants `_ECHAR`, `_DLCHAR`, `_DWCHAR`, `TABSIZE`, and `MAXLINE`.

## Control Flow
The narrow and wide implementations are structurally parallel. Each saves the current input mode flags, disables built-in echo, forces cbreak, forces blocking input, refreshes the window, then loops on `wgetch()`: tab expands to spaces, erase removes one stored character, kill-line removes the full buffer, kill-word removes trailing spaces then the prior word, newline terminates, and ordinary non-keycode characters append until the caller limit is reached. Before returning it null-terminates the buffer and restores the old input mode flags.

## Dependencies
Depends directly on `wgetch()` and output helpers like `waddch()`, `waddstr()`, `beep()`, and `wrefresh()`. Under `PDC_WIDE`, the narrow API becomes a conversion wrapper around the wide implementation via `PDC_wcstombs()`.

## Integration Points
This module is the string source used indirectly by `scanw.c`. Its line-editing semantics are tied to `termattr.c` control-character conventions and to the mode switches provided by `inopts.c`.

## Risks
Mode restoration is manual; any future early return added inside the loop could leave `SP->echo`, `SP->cbreak`, or `_nodelay` altered. The narrow implementation only appends characters when `!SP->key_code && ch < 0x100`, so special keys are silently ignored rather than terminating input. The nominally unbounded `wgetstr()` path still caps input to `MAXLINE`.

## Test/Build Signals
Important checks are buffer-length limits, tab expansion relative to starting cursor column, erase/kill-word behavior, restoration of prior input modes, and wide/narrow conversion under `PDC_WIDE`. The embedded documentation explicitly warns callers about `wgetstr()` overflow risk and favors `wgetnstr()`.
