# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_hd.h

## Purpose
This header defines the internal HPACK data model and API used by nghttp2. It describes the static token space, dynamic table entry layout, compressor/decompressor contexts, incremental inflate state machine enums, and the public internal entry points for HPACK encode/decode and table introspection.

## Important APIs/Data Structures
- Global HPACK constants: default table sizes, per-entry overhead, `NGHTTP2_HD_MAX_NV`, and `NGHTTP2_STATIC_TABLE_LENGTH`.
- `nghttp2_token`: generated enum mapping well-known header names into stable token IDs aligned with the static table.
- `nghttp2_hd_nv`: internal header field representation built on refcounted `nghttp2_rcbuf` name/value storage plus token and flags.
- `nghttp2_hd_entry`, `nghttp2_hd_static_entry`, `nghttp2_hd_ringbuf`, `nghttp2_hd_context`, and `nghttp2_hd_map`: the core storage structures for static and dynamic table management.
- State enums: `nghttp2_hd_opcode`, `nghttp2_hd_inflate_state`, and `nghttp2_hd_indexing_mode`.
- `struct nghttp2_hd_deflater` and `struct nghttp2_hd_inflater`: full codec state, including negotiated table sizes, buffers, Huffman context, incremental parse fields, and sticky error state.
- Encode/decode APIs and helper accessors, including Huffman declarations re-exported from this layer.

## Control Flow
The header exposes two major flows. Deflater APIs initialize state, optionally change negotiated table size, encode one header block into either `nghttp2_bufs`, a flat buffer, or a vector sink, and allow later inspection of dynamic table contents. Inflater APIs initialize state, consume a possibly fragmented header block incrementally until one header is emitted or the block ends, reset end-of-block bookkeeping, and expose their dynamic table state for inspection. The state enums show that inflation alternates between opcode parsing, table-size updates, index decoding, and name/value length plus content reads.

## Dependencies
- `<nghttp2/nghttp2.h>` for public types and flags.
- `nghttp2_hd_huffman.h`, `nghttp2_buf.h`, `nghttp2_mem.h`, and `nghttp2_rcbuf.h`.

## Integration Points
- `nghttp2_hd.c` implements the full API and relies on these layout definitions directly.
- `nghttp2_frame.h` consumes the deflater type for header-block packing functions.
- Debug and test utilities can inspect compressor/decompressor tables through the getter APIs declared here.

## Risks
- This header exposes many internal layout details, so implementation changes must stay synchronized across all HPACK-related code.
- The token enum is generated and coupled to static table ordering; accidental drift would break lookup and compression logic.
- The inflater struct stores incremental parsing state directly, making API misuse across header-block boundaries a realistic source of bugs if callers skip `nghttp2_hd_inflate_end_headers`.

## Test/Build Signals
- Several macros and declarations are marked as exported for unit tests, indicating direct structural assertions are expected.
- Because this header defines state machine enums and table layout, compile-time consumers are sensitive to any reordering or semantic change.
