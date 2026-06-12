# Research: sources/ccache/src/ccache/util/memorymap.cpp
## Purpose
`memorymap.cpp` implements platform-specific file mapping and unmapping, allowing ccache utilities to access shared mapped file memory through a single RAII type.

## Important APIs/Data Structures
The key entry point is `MemoryMap::map(int fd, size_t size)`. Internally the file uses `mmap`/`munmap` on POSIX and `CreateFileMappingA`/`MapViewOfFile`/`UnmapViewOfFile` on Windows.

## Control Flow
`map()` translates an fd into a mapping, returns an error string on failure, and constructs a `MemoryMap` with the relevant bookkeeping. `unmap()` is idempotent and clears state after calling the OS unmap primitives. Move operations transfer pointer plus size/handle ownership.

## Dependencies
It depends on `format.hpp` for Windows error strings, `wincompat.hpp`, `<sys/mman.h>` on POSIX, and Win32 mapping APIs on Windows.

## Integration Points
This module is the natural bridge when a caller already has an fd from `util::Fd` or `TemporaryFile` and wants mapped rather than streamed access.

## Risks
The POSIX implementation does not inspect `munmap` errors, and the Windows path uses ANSI mapping creation helpers. Mapping is read/write shared, so caller assumptions about immutability or isolation would be wrong.

## Test/Build Signals
Distinct `_WIN32` and non-Windows implementations should both be exercised. Mapping and move/unmap lifecycle tests are more important than pure compilation here.
