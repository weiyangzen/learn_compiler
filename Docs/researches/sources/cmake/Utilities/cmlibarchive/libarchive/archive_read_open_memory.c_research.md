# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_open_memory.c

## Purpose
This file exposes an in-memory archive source. It is primarily intended to make test harnesses and synthetic readers easy by mapping a static buffer into libarchive's open/read/seek/skip callback model.

## Important APIs/data structures
- `struct read_memory_data` tracks the start pointer, current cursor, end pointer, and configured logical read block size.
- `archive_read_open_memory()` is the public convenience API that uses the whole buffer as one read chunk.
- `archive_read_open_memory2()` allows a caller to choose a smaller `read_size`, explicitly to exercise reblocking logic inside libarchive.
- `memory_read_open()` is a no-op opener.
- `memory_read()` returns the current pointer and advances by at most `read_size`.
- `memory_read_skip()` advances in multiples of `read_size`, intentionally rounding down to emulate block behavior.
- `memory_read_seek()` adjusts the cursor for `SEEK_SET`, `SEEK_CUR`, and `SEEK_END`, clipping to buffer bounds and returning `ARCHIVE_FAILED` for out-of-range requests.

## Control flow
1. `archive_read_open_memory2()` allocates `read_memory_data`, initializes buffer bounds, and registers callbacks.
2. `archive_read_open1()` begins consuming the buffer through `memory_read()`.
3. Reads expose the underlying memory directly rather than copying, so the archive core sees borrowed slices of the caller's buffer.
4. Skip and seek operations mutate the cursor only; there is no OS interaction.
5. Close frees only the adapter state because the underlying buffer remains caller-owned.

## Dependencies
- Only minimal runtime dependencies: `errno`, `stdlib`, `string.h`, and libarchive's callback APIs from `archive.h`.
- No external decompression libraries or platform-specific file interfaces are involved.

## Integration points
- This adapter plugs into the same callback machinery as file- and descriptor-based readers, which makes it a cheap way to drive the full format/filter stack.
- The deliberate block-size behavior in `memory_read()` and `memory_read_skip()` is designed to exercise internal buffering paths elsewhere in `archive_read`.

## Risks
- `memory_read_seek()` performs pointer arithmetic before bounds checks; correctness relies on callers not supplying offsets that overflow host pointer arithmetic.
- The helper borrows the caller's buffer for the archive lifetime, so use-after-free is possible if the caller releases memory too early.
- Skip rounds down to multiples of `read_size`; this is intentional for testing but makes it a poor fit for callers expecting maximal skip behavior.

## Test/build signals
- Source comments explicitly frame `archive_read_open_memory2()` as a test-harness API, which is a strong signal that this file exists mainly to improve internal coverage.
- Useful validation signals are small `read_size` values, boundary seeks, and end-of-buffer behavior with zero-copy reads.
- There are no optional compile-time backends here, so portability risk is low compared with other reader adapters.
