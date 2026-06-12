# Research: sources/cmake/Utilities/cmpdcurses/wincon/pdcclip.c

## Purpose
Implements Windows console clipboard access for the PDCurses backend. It provides text get/set/free/clear primitives used by higher-level input features such as selection copy/paste.

## Important APIs/Data Structures
Public backend APIs are `PDC_getclipboard()`, `PDC_setclipboard()`, `PDC_freeclipboard()`, and `PDC_clearclipboard()`. The implementation uses Win32 clipboard handles (`HANDLE`, `HGLOBAL`) and chooses `CF_UNICODETEXT` or `CF_OEMTEXT` based on `PDC_WIDE`.

## Control Flow
`PDC_getclipboard()` opens the clipboard, fetches text data, allocates a return buffer, converts from wide text when needed, reports its length, and closes the clipboard. `PDC_setclipboard()` opens the clipboard, allocates a movable global block, copies caller text into it with optional multibyte-to-wide conversion, empties the clipboard, installs the new data, closes the clipboard, and frees the global block. `PDC_freeclipboard()` and `PDC_clearclipboard()` are thin wrappers around `GlobalFree()` and `EmptyClipboard()`.

## Dependencies
Depends on the Windows API exposed through `pdcwin.h` and on conversion helpers `PDC_wcstombs()`/`PDC_mbstowcs()` in wide builds. Higher-level clipboard semantics are provided by `getch.c`.

## Integration Points
`getch.c` uses these functions for Shift-C copy and Shift-V paste, so backend clipboard behavior directly affects interactive text selection features. Error codes returned here propagate back into those flows.

## Risks
`PDC_setclipboard()` frees `ptr1` after a successful `SetClipboardData()`, but Win32 clipboard ownership convention normally transfers that handle to the system; freeing it afterward is risky and may be a bug depending on platform behavior. `PDC_clearclipboard()` calls `EmptyClipboard()` without opening the clipboard first, which may fail or depend on prior external state. The code also treats the raw handle from `GetClipboardData()` as directly readable memory without an explicit `GlobalLock()`.

## Test/Build Signals
Backend-specific tests should verify round-tripping text, wide/narrow conversion, and error paths when clipboard access is denied. Given the handle-lifetime concerns, this file deserves real integration testing on Windows rather than only compile-time coverage.
