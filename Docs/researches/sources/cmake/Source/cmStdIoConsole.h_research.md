# Research: sources/cmake/Source/cmStdIoConsole.h
## Purpose
Declares the RAII console adapter that enables UTF-8-safe use of `cin`, `cout`, and `cerr`, primarily on Windows.

## Important APIs/Data Structures
The public API is the move-only `cm::StdIo::Console` class, which privately derives from `Init` so standard streams are initialized first. On Windows it stores a hidden `Impl` in a `std::unique_ptr`.

## Control Flow
Construction applies stream adaptations and destruction restores prior stream buffers or modes. On non-Windows platforms the class exists but does nothing beyond inherited initialization.

## Dependencies
Depends on `cmStdIoInit.h` and, under `_WIN32`, `<memory>` for the pimpl.

## Integration Points
Intended to be instantiated at the beginning of `main` so subsequent console I/O goes through the right encoding or binary-mode path.

## Risks
Callers must honor the lifetime guidance in the comment; if no instance is created, Windows console I/O falls back to the platform default behavior. The real behavior is platform-conditional and hidden in the implementation.

## Test/Build Signals
The header's main signal is its strict move-only RAII design. Runtime validation belongs in end-to-end console tests, especially on Windows.
