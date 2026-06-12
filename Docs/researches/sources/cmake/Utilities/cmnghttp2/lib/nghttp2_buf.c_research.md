# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_buf.c

## Purpose

`nghttp2_buf.c` implements mutable byte-buffer primitives for nghttp2, including single contiguous buffers and linked chains of buffers. It provides allocation, growth, wrapping, append, flatten, reset, and traversal behavior that higher layers can use to assemble protocol frames and temporary byte sequences without exposing allocator details directly.

## Important APIs/Data Structures

- `nghttp2_buf_init()`, `nghttp2_buf_init2()`, `nghttp2_buf_free()`, `nghttp2_buf_reserve()`, `nghttp2_buf_reset()`, and `nghttp2_buf_wrap_init()` manage a single `nghttp2_buf`.
- `nghttp2_bufs_init()`, `nghttp2_bufs_init2()`, and `nghttp2_bufs_init3()` initialize a chained-buffer container with chunk sizing, maximum chunk count, chunk retention, and optional leading offset.
- `nghttp2_bufs_realloc()` replaces the existing chain with a newly allocated first chunk while preserving container configuration such as offset.
- `nghttp2_bufs_wrap_init()` and `nghttp2_bufs_wrap_init2()` construct chained buffers over externally owned memory or vectors instead of allocating payload storage.
- `nghttp2_bufs_add()`, `nghttp2_bufs_addb()`, `nghttp2_bufs_addb_hold()`, `nghttp2_bufs_orb()`, and `nghttp2_bufs_orb_hold()` append bytes or modify the current tail byte.
- `nghttp2_bufs_remove()` and `nghttp2_bufs_remove_copy()` flatten the chain into contiguous output.
- `nghttp2_bufs_reset()`, `nghttp2_bufs_advance()`, `nghttp2_bufs_next_present()`, `nghttp2_bufs_seek_last_present()`, and `nghttp2_bufs_len()` provide traversal and reuse support.
- Key inferred structures are `nghttp2_buf`, `nghttp2_buf_chain`, `nghttp2_bufs`, `nghttp2_mem`, and `nghttp2_vec`, all referenced here but defined in included headers not part of this work item.

## Control Flow

- Single-buffer initialization starts with null pointers and optionally calls `nghttp2_buf_reserve()` to allocate initial storage.
- `nghttp2_buf_reserve()` checks current capacity, grows geometrically with `max(new_cap, cap * 2)`, reallocates through the pluggable allocator, and re-bases internal cursor pointers after relocation.
- Chained-buffer initialization validates arguments, allocates the first chain node through `buf_chain_new()`, stores allocator/configuration fields, and shifts the writable region right by the requested offset.
- Appending bulk data in `nghttp2_bufs_add()` loops until all bytes are copied, filling the current chunk, then calling `bufs_alloc_chain()` when capacity is exhausted.
- Single-byte append helpers route through `bufs_ensure_addb()`, which either reuses remaining space or advances to a new chunk.
- Flattening in `nghttp2_bufs_remove()` computes the total length, allocates one contiguous output buffer, then copies each chain segment in order.
- Resetting in `nghttp2_bufs_reset()` rewinds each retained chunk, reapplies the configured offset, frees surplus chunks beyond `chunk_keep`, and rewinds `cur` to `head`.
- Traversal helpers either advance to an existing next chain, allocate a new one if limits allow, or report buffer exhaustion with `NGHTTP2_ERR_BUFFER_ERROR`.

## Dependencies

- Direct includes are `nghttp2_buf.h`, `stdio.h`, `nghttp2_helper.h`, and `nghttp2_debug.h`, plus `assert.h` only under `__clang_analyzer__`.
- The implementation depends heavily on external helper macros/functions inferred from symbol use: `nghttp2_mem_malloc`, `nghttp2_mem_realloc`, `nghttp2_mem_free`, `nghttp2_max_size`, `nghttp2_min_size`, `nghttp2_cpymem`, `nghttp2_buf_cap`, `nghttp2_buf_avail`, `nghttp2_buf_len`, and `nghttp2_buf_shift_right`.
- Error returns rely on public nghttp2 codes such as `NGHTTP2_ERR_NOMEM`, `NGHTTP2_ERR_INVALID_ARGUMENT`, and `NGHTTP2_ERR_BUFFER_ERROR`.
- Allocation is abstracted through `nghttp2_mem`, which allows embedding code to supply custom memory hooks.

## Integration Points

- Frame-building and serialization code elsewhere in nghttp2 can use these routines to accumulate headers, payloads, and control frames incrementally.
- The optional `offset` logic suggests an integration point with framing code that reserves leading bytes for frame headers before appending payload content.
- The wrap-based initializers let other components present already-owned byte regions or scatter/gather vectors through the same chained-buffer traversal API without copying on input.
- Debug builds integrate through `DEBUGF(...)`, and static-analysis builds integrate through the `__clang_analyzer__` assertions.

## Risks

- `nghttp2_buf_reserve()` re-bases `pos`, `last`, and `mark` using pointer subtraction from `buf->begin`. This assumes those cursors are either null in the same state as `begin` or valid pointers into the old allocation.
- `nghttp2_bufs_realloc()` frees the existing chain before installing the new buffer state. If callers expected payload preservation, this function would be destructive by design.
- `nghttp2_bufs_wrap_free()` frees `bufs->head` as a single allocation, which matches `nghttp2_bufs_wrap_init2()` only because that function allocates one contiguous array of `nghttp2_buf_chain` objects. Misuse with a differently constructed wrapped chain would be unsafe.
- The append helpers that use `_hold` write the byte without advancing `last`, which is intentional but easy to misuse if callers forget that they have not committed the byte to length yet.
- Capacity management is bounded by `max_chunk`; once reached, further appends fail with `NGHTTP2_ERR_BUFFER_ERROR`, so upstream code must handle partial construction paths cleanly.

## Test/Build Signals

- The file is written around allocator abstraction and explicit error codes, which signals that it is expected to run in constrained or embeddable environments rather than assuming libc allocation directly.
- `DEBUGF(...)` instrumentation and `__clang_analyzer__` asserts show this module has been prepared for debug logging and static-analysis checking.
- The presence of both owned-allocation and wrap/no-copy entry points suggests this module is performance-sensitive infrastructure used by multiple higher-level call paths.
- No tests or build commands were run for this task; the report is based solely on the control paths and symbol usage visible in this file.
