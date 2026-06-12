# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/outqueue.h

## Purpose
Defines the queue and buffer structures plus helper contracts used for ordered output delivery in multithreaded coding paths.

## Important APIs/Data Structures
- `struct lzma_outbuf_s`: per-worker output buffer with queue links, worker callback pointer, readable-byte count, finished flag, finish return code, block size metadata, and flexible payload array.
- `lzma_outq`: queue head/tail, read position, cache list, memory counters, and buffer-count limits.
- API declarations for initialization, cache control, buffer acquisition, readback, partial-output enablement, and memory-usage estimation.
- Inline helpers: `lzma_outq_has_buf()`, `lzma_outq_is_empty()`, `lzma_outq_outbuf_memusage()`.

## Control Flow
The header itself contains only inline predicates and memory-size arithmetic. Its comments define the concurrency model: workers update certain fields, the main thread reads them under a mutex, and partial-output enabling is only meaningful for the oldest queued buffer.

## Dependencies
Includes `common.h`.

## Integration Points
Shared by `outqueue.c` and multithreaded stream coders that need deterministic output ordering and bounded memory accounting.

## Risks
The struct fields are explicitly cross-thread shared, so misuse without proper external locking would create races. The flexible-array allocation contract also means callers must size buffers carefully to avoid overflow.

## Test/Build Signals
The extensive comments are effectively part of the API contract. The inline helpers codify assumptions used heavily by threaded decoders.
