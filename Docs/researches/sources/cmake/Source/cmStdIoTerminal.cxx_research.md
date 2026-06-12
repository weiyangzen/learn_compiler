# Research: sources/cmake/Source/cmStdIoTerminal.cxx
## Purpose
Implements colored terminal output for the stdio subsystem, supporting VT100 escape sequences and native Windows console attributes.

## Important APIs/Data Structures
The file defines `kVT100Codes` for each `TermAttr`, Windows attribute lookup tables under `_WIN32`, and a cached `TermEnv` probe that interprets `NO_COLOR`, `CLICOLOR_FORCE`, `CLICOLOR`, and `MAKE_TERMOUT`. The internal `Print` helper accepts a lambda that writes to a chosen `OStream`.

## Control Flow
At print time the code chooses a terminal mode by preferring the environment override cache and otherwise the stream's detected `TermKind`. It either emits plain text, wraps the write with VT100 escape codes, or temporarily changes Windows console attributes around the write and restores them afterward.

## Dependencies
Depends on `cmStdIoTerminal.h`, `cmStdIoStream.h`, `cmSystemTools`, `cm::optional`, and Windows console APIs when available.

## Integration Points
This is the presentation layer on top of `cmStdIoStream`; callers pass an `OStream`, a `TermAttrSet`, and text, and the file handles platform-specific coloring details.

## Risks
`TermEnv` is computed once at static initialization, so later environment changes are ignored. The VT100 table leaves `BackgroundBold` empty, and Windows attribute behavior is limited to what `SetConsoleTextAttribute` supports.

## Test/Build Signals
Useful signals include respecting `NO_COLOR` and `CLICOLOR_FORCE`, correct VT100 output on terminals, and correct attribute restoration on native Windows consoles.
