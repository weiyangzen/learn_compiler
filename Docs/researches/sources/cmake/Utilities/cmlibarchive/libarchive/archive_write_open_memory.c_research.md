# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_open_memory.c

## Purpose
This file provides an in-memory write backend so callers can serialize an archive directly into a caller-owned buffer.

## Important APIs/Data Structures
- `struct write_memory_data`: tracks the destination buffer, total capacity, bytes used, and an optional external `size_t *` updated after each write.
- `archive_write_open_memory(struct archive *a, void *buff, size_t buffSize, size_t *used)`: public entry point.
- Callbacks: `memory_write_open`, `memory_write`, `memory_write_free`.

## Control Flow
- `archive_write_open_memory` allocates state, stores the caller buffer metadata, and binds callbacks through `archive_write_open2`.
- `memory_write_open` resets `used`, updates the caller-visible size, and disables archive end padding by default by setting bytes-in-last-block to `1` if unset.
- `memory_write` bounds-checks the remaining capacity, copies bytes with `memcpy`, advances `used`, and keeps the caller-visible size synchronized on every call.
- `memory_write_free` releases only the wrapper state.

## Dependencies
- Standard memory functions: `calloc`, `memcpy`, `free`.
- Libarchive write-open plumbing and last-block configuration APIs.

## Integration Points
- This backend is especially useful for tests, FFI callers, and applications that want a complete archive blob without temporary files.
- It sits beneath normal format and filter logic, so compressed or containerized output still flows through the same streaming interface.

## Risks
- Capacity exhaustion is fatal; there is no growth path or partial-success mode.
- The caller retains ownership of the backing buffer and must size it correctly for the final archive plus filters.

## Test/Build Signals
- Straightforward tests should validate exact `used` tracking, zero-length writes, padding suppression, and error handling when the archive exceeds the buffer.
