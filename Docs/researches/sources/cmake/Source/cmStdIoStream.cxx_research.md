# Research: sources/cmake/Source/cmStdIoStream.cxx
## Purpose
Implements metadata wrappers around stdin, stdout, and stderr, including terminal-kind detection and Windows console mode management.

## Important APIs/Data Structures
`Stream` stores the bound C++ stream, file descriptor, terminal kind, and on Windows the console handle plus original mode. Non-Windows terminal detection uses the sorted `kVT100Names` table and `TermIsVT100()`.

## Control Flow
Construction reads the file descriptor from the associated `FILE*`. On Windows it probes `GetConsoleMode`, tries to enable VT input/output support, and classifies the stream as `VT100` or fallback `Console`; on non-Windows it marks the stream as `VT100` only when `isatty` succeeds and `$TERM` matches the whitelist. Destruction restores original console modes on Windows.

## Dependencies
Depends on `cmStdIoStream.h`, `cm_fileno.hxx`, Windows or POSIX handle APIs, and `cmSystemTools` for environment lookups on non-Windows hosts.

## Integration Points
This file provides the global `In()`, `Out()`, and `Err()` metadata consumed by console adaptation and colored terminal printing.

## Risks
Terminal detection is heuristic: the POSIX path trusts a fixed `$TERM` whitelist, and the Windows VT-enablement path may fail silently into the less capable `Console` mode. The Windows destructor flushes and mutates shared global streams, so ordering with other shutdown logic matters.

## Test/Build Signals
Signals include correct classification for TTY vs redirected streams, VT enablement on modern Windows consoles, and restoration of original console modes after use.
