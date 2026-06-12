# Research: sources/ccache/src/ccache/util/fd.hpp
## Purpose
`util::Fd` is a tiny RAII wrapper for raw file descriptors. It centralizes ownership transfer and close-on-destruction behavior so callers in the util layer can avoid descriptor leaks during normal and error paths.

## Important APIs/Data Structures
The main data member is `int m_fd`, initialized to `-1` as the invalid sentinel. Important operations are the move constructor, move assignment, `close()`, `release()`, `get()`, and the checked dereference operator `operator*()`.

## Control Flow
Construction stores a descriptor, move operations steal ownership via `release()`, and destruction unconditionally calls `close()`. `close()` only invokes `::close` when `m_fd != -1`, then invalidates the wrapper by calling `release()`.

## Dependencies
The header depends on `noncopyable.hpp` to disable copy semantics, `assertions.hpp` for the checked dereference, and `wincompat.hpp` plus optional `<unistd.h>` for portable low-level close support.

## Integration Points
This wrapper is used throughout file, temp-file, and mapping utilities where descriptors cross helper boundaries. It is the common ownership type for `TemporaryFile`, file copy/read helpers, and any code that needs exception-safe cleanup around POSIX-style APIs.

## Risks
The implementation assumes `::close` exists; the portability story comes from `wincompat.hpp` and platform headers. There is no error propagation from the destructor, so close failures are intentionally silent during scope exit.

## Test/Build Signals
The file is header-only and fully inlined, so compile coverage matters more than link coverage. Build behavior depends on `HAVE_UNISTD_H` and Windows compatibility shims.
