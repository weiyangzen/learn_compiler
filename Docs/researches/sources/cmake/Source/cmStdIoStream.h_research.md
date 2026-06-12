# Research: sources/cmake/Source/cmStdIoStream.h
## Purpose
Declares metadata wrappers for the process standard streams and the terminal-kind abstraction used by the stdio subsystem.

## Important APIs/Data Structures
`TermKind` distinguishes no terminal, VT100 terminals, and on Windows non-VT console terminals. `Stream` exposes `Kind()`, `IOS()`, and `FD()`, with `Console()` available on Windows. `IStream` and `OStream` provide typed accessors for stdin and stdout/stderr, and free functions `In()`, `Out()`, and `Err()` expose the global instances.

## Control Flow
The header defines the ownership and interface contract; the implementation performs terminal detection and optional console-mode restoration.

## Dependencies
Depends on `<cstdio>`, `<iosfwd>`, and `cmConfigure.h`.

## Integration Points
Consumed by `cmStdIoInit`, `cmStdIoConsole`, and `cmStdIoTerminal` to reason about the standard streams without reaching directly into C runtime details.

## Risks
The typed `IOS()` accessors rely on `dynamic_cast` to recover `std::istream` or `std::ostream`, so misuse of construction assumptions would surface at runtime. Windows-specific fields are hidden behind preprocessor guards, which keeps portability but splits behavior across platforms.

## Test/Build Signals
Compile-time signals are mostly the class hierarchy and platform guards. Runtime validation requires checking terminal-kind classification and descriptor exposure for all three standard streams.
