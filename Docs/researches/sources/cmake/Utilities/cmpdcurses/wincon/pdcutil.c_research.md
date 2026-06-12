# Research: sources/cmake/Utilities/cmpdcurses/wincon/pdcutil.c

## Purpose
This file provides a minimal set of generic utility hooks for the WinCon backend: audible feedback, millisecond sleep, and platform name reporting.

## Important APIs/Data Structures
- `PDC_beep()`: emits a Windows message beep.
- `PDC_napms(int)`: sleeps for the requested duration and services blink timing first.
- `PDC_sysname()`: returns the backend platform name string.
- Uses shared globals `SP` and `pdc_last_blink`.

## Control Flow
`PDC_beep()` is a direct wrapper around `MessageBeep`. `PDC_napms()` checks whether blink is enabled in `SP->termattrs` and whether at least 500 ms have elapsed since the last blink update; if so it triggers `PDC_blink_text()` before sleeping with `Sleep(ms)`. `PDC_sysname()` returns a constant `"Windows"` string.

## Dependencies
- `pdcwin.h` for Win32 declarations and access to `SP`.
- Win32 APIs `MessageBeep`, `GetTickCount`, and `Sleep`.
- `PDC_blink_text()` from the rendering side of the backend.

## Integration Points
- `PDC_napms()` is the time-based maintenance hook that keeps software blink behavior alive when applications sleep.
- `PDC_sysname()` feeds higher-level platform reporting or diagnostics in the curses layer.

## Risks
- Blink servicing is opportunistic and only happens when callers use `PDC_napms()`, so idle redraw behavior depends on application sleep patterns.
- `GetTickCount()` wraparound is ignored; practical impact is low but timing comparisons are not strictly monotonic over long uptimes.

## Test/Build Signals
- No local tests exist.
- Build requirements are minimal: Win32 APIs plus shared PDCurses state.
- Runtime signals are simple: beep should be audible, `napms` should delay roughly as requested, and blink-capable text should continue toggling across sleep calls.
