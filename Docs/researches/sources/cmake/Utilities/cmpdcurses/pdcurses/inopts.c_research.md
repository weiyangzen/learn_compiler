# Research: sources/cmake/Utilities/cmpdcurses/pdcurses/inopts.c

## Purpose
Implements input-mode configuration APIs such as cbreak/raw/echo/keypad/nodelay/timeout. This file does not read input itself; it mutates `SCREEN` or `WINDOW` flags that `getch.c` later interprets.

## Important APIs/Data Structures
Important functions are `cbreak()`, `nocbreak()`, `echo()`, `noecho()`, `halfdelay()`, `keypad()`, `meta()`, `nl()`, `nonl()`, `nodelay()`, `raw()`, `noraw()`, `wtimeout()`, and `is_keypad()`. The principal state is `SP->cbreak`, `SP->echo`, `SP->delaytenths`, `SP->raw_inp`, `SP->autocr`, and window-local flags `_use_keypad`, `_nodelay`, `_delayms`.

## Control Flow
Most functions are simple null checks plus flag assignments. `halfdelay()` sets `delaytenths`, `raw()`/`noraw()` also call the backend `PDC_set_keyboard_binary()`, and `wtimeout()` translates a signed millisecond API into `_nodelay` and `_delayms` combinations that `wgetch()` polls in 50 ms units.

## Dependencies
Depends on global `SP`, `stdscr`, and the backend keyboard-binary toggle. Several compatibility APIs (`intrflush`, `notimeout`, `typeahead`, `qiflush`, `noqiflush`) are stubs kept only for API completeness.

## Integration Points
`wgetch()` is the main consumer: it reads these flags to decide whether to buffer by line, echo characters, translate carriage returns, reject special keys, or time out. Window constructors and clones need to preserve these per-window fields for consistent behavior.

## Risks
`meta()` is implemented as a raw-input toggle rather than an 8-bit-meta-mode abstraction, so code ported from other curses variants may infer more than this file provides. `wtimeout()` comments mention forced nonblocking behavior for positive delays, but the `_nodelay` assignment is commented out, so semantics depend on `wgetch()` honoring `_delayms` separately. Stubbed compatibility APIs can hide platform behavior differences.

## Test/Build Signals
Regression tests should combine these setters with actual `wgetch()` behavior rather than asserting flags alone, especially for `halfdelay()`, `raw()`, `keypad()`, and `wtimeout()`. The file is platform-light, but backend builds must still provide `PDC_set_keyboard_binary()`.
