# Research: sources/cmake/Source/cmStdIoConsole.cxx
## Purpose
Implements Windows-specific console adaptation so `cin`, `cout`, and `cerr` can behave as UTF-8 streams regardless of the active console code page, while remaining a no-op on non-Windows hosts.

## Important APIs/Data Structures
`ConsoleBufRead` and `ConsoleBufWrite` are custom `std::streambuf` implementations that convert between UTF-8 and wide-character Windows console APIs. `Console::Impl::RAII` swaps stream buffers or changes file-descriptor mode, and `Console::Impl` owns one adapter for stdin, stdout, and stderr.

## Control Flow
For Windows console handles with non-UTF-8 code pages, input uses `ReadConsoleW` plus `WideCharToMultiByte`, and output uses `MultiByteToWideChar` plus `WriteConsoleW`. If the stream is not attached to such a console, the code switches the descriptor to binary mode instead. Destruction restores the original streambuf or file mode.

## Dependencies
Depends on `cmStdIoConsole.h`, `cmStdIoStream.h`, Windows console APIs, `_setmode`, and UTF-8 helper tables from `cm_utf8.h`.

## Integration Points
Constructing `cm::StdIo::Console` near process startup upgrades the global standard C++ streams established by `cmStdIo::Init`. It works together with `cmStdIoStream` metadata to decide whether a console handle exists.

## Risks
The Windows-only conversion path is complex and buffer-sensitive, especially around partial UTF-8 code points, rollover handling, and flush behavior. Conversion or console API failure typically returns EOF or falls back silently, so diagnostics are limited.

## Test/Build Signals
Builds exercise a large amount of `_WIN32`-guarded code. Useful runtime signals would include round-tripping UTF-8 through Windows consoles, verifying binary-mode behavior for redirected streams, and confirming mode restoration on destruction.
