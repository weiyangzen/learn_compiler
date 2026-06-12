# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_buf.h

## Purpose
This header defines the internal byte-buffer abstractions used by the bundled nghttp2 library to assemble and consume protocol data. It exposes a single contiguous buffer type (`nghttp2_buf`) and a chained multi-buffer writer/reader type (`nghttp2_bufs`) that higher-level code uses for frame serialization, HPACK output, and temporary wrapped views over caller-owned memory.

## Important APIs/Data Structures
- `nghttp2_buf`: pointer-based slice with `begin`, `end`, `pos`, `last`, and `mark`. The invariants are documented inline: the live region is `[pos, last)` inside `[begin, end)`.
- Buffer macros such as `nghttp2_buf_len`, `nghttp2_buf_avail`, `nghttp2_buf_cap`, `nghttp2_buf_shift_left`, and `nghttp2_buf_shift_right` provide low-cost pointer arithmetic relied on by packers.
- `nghttp2_buf_chain`: singly linked list node embedding one `nghttp2_buf`.
- `nghttp2_bufs`: chain manager with `head`, `cur`, allocator handle, per-chunk sizing (`chunk_length`, `max_chunk`, `chunk_used`, `chunk_keep`), and `offset` for reserving prefix bytes before payload writes.
- Initialization and ownership APIs split into allocating variants (`nghttp2_buf_init2`, `nghttp2_bufs_init*`) and wrapped non-owning variants (`nghttp2_buf_wrap_init`, `nghttp2_bufs_wrap_init*`).
- Mutation APIs cover growth and append patterns: `nghttp2_buf_reserve`, `nghttp2_bufs_realloc`, `nghttp2_bufs_add`, `nghttp2_bufs_addb`, `nghttp2_bufs_orb`, `nghttp2_bufs_advance`.
- Consumption/reset APIs include `nghttp2_bufs_remove`, `nghttp2_bufs_remove_copy`, `nghttp2_bufs_reset`, `nghttp2_bufs_seek_last_present`, `nghttp2_bufs_next_present`, and `nghttp2_bufs_len`.

## Control Flow
Callers either initialize owned storage or wrap existing storage, then append bytes through `nghttp2_bufs_add*` or direct pointer writes against `bufs->cur->buf`. The `offset` field lets callers reserve header space before payload emission and later shift back to prepend protocol metadata. When capacity is exhausted, `nghttp2_bufs` can advance to another chunk or reallocate depending on initialization mode. Reset paths keep a configurable prefix of allocated chunks (`chunk_keep`) so repeated frame packing reuses memory instead of reallocating from scratch.

## Dependencies
- Public types from `<nghttp2/nghttp2.h>`, notably `nghttp2_vec` and `nghttp2_ssize`.
- Internal allocator abstraction from `nghttp2_mem.h`.
- Internal support definitions from `nghttp2_int.h`.

## Integration Points
- `nghttp2_frame.c` uses `nghttp2_bufs` for serializing every HTTP/2 frame and depends on `offset`/`pos` manipulation to prepend frame headers and padding.
- `nghttp2_hd.c` and `nghttp2_hd_huffman.c` use `nghttp2_bufs` as the sink for HPACK and Huffman output.
- Wrapped initialization APIs are used by compatibility entry points that serialize into caller-provided flat buffers or vector buffers.

## Risks
- The API is pointer-heavy and depends on callers respecting initialization mode; wrapped buffers explicitly forbid later allocation-oriented operations like `nghttp2_bufs_realloc`.
- Many functions rely on reserved prefix space via `offset`; incorrect setup would corrupt prepended frame headers.
- Capacity and chain-count limits (`max_chunk`) can surface as buffer errors in higher layers and are part of normal control flow.
- The header documents ownership differences carefully; mismatching `*_free` and `*_wrap_free` would be a likely maintenance hazard.

## Test/Build Signals
- The header exports several helpers explicitly intended for reuse across frame and HPACK code, indicating it is foundational for unit coverage in those modules.
- Some constants and behaviors are documented in terms of negative nghttp2 error codes, which means downstream tests likely validate exact failure propagation rather than only success paths.
