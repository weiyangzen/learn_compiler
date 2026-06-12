# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_hd.c

## Purpose
This is the core HPACK implementation for the bundled nghttp2 library. It maintains the static and dynamic header tables, compresses name/value pairs into HPACK header blocks, decompresses streamed header blocks back into header entries, and enforces table-size and integer/Huffman decoding rules from the HPACK specification.

## Important APIs/Data Structures
- Static table machinery: generated `static_table[]`, `lookup_token`, and token enum coupling from `nghttp2_hd.h`.
- Dynamic table storage: `nghttp2_hd_context`, `nghttp2_hd_ringbuf`, and `nghttp2_hd_map`.
- Entry management: `nghttp2_hd_entry_init`, `nghttp2_hd_entry_free`, `add_hd_table_incremental`, `hd_context_shrink_table_size`.
- Deflater lifecycle and entry points: `nghttp2_hd_deflate_init*`, `nghttp2_hd_deflate_hd_bufs`, `nghttp2_hd_deflate_hd2`, `nghttp2_hd_deflate_hd_vec2`, `nghttp2_hd_deflate_bound`, `nghttp2_hd_deflate_change_table_size`.
- Inflater lifecycle and entry points: `nghttp2_hd_inflate_init`, `nghttp2_hd_inflate_hd_nv`, `nghttp2_hd_inflate_hd3`, `nghttp2_hd_inflate_change_table_size`, `nghttp2_hd_inflate_end_headers`.
- Integer and literal encoders/decoders: `count_encoded_length`, `encode_length`, `decode_length`, `emit_table_size`, `emit_indexed_block`, `emit_indname_block`, `emit_newname_block`, `emit_string`.
- Incremental parse state: `nghttp2_hd_inflate_state`, `nghttp2_hd_opcode`, `nghttp2_hd_huff_decode_context`, plus `namebuf`/`valuebuf` and keepalive rcbuf pointers inside `nghttp2_hd_inflater`.

## Control Flow
Deflation begins by optionally emitting pending dynamic table size updates, then processes each `nghttp2_nv` through `deflate_nv`. That routine tokenizes the name, chooses indexing mode (`with indexing`, `without indexing`, or `never indexing`) based on header semantics and size heuristics, searches the dynamic table and then static table, optionally inserts a new dynamic-table entry, and emits either indexed, indexed-name literal, or new-name literal representations. String fields are Huffman-encoded only when the compressed form is shorter.

Inflation is an explicit state machine in `nghttp2_hd_inflate_hd_nv`. It consumes a header block incrementally, starting from opcode classification, then reading dynamic table size updates, indexed references, or literal name/value lengths. For Huffman-encoded strings it initializes a decoder context and appends decoded bytes into rcbuf-backed temporary buffers. When a full header field has been reconstructed, it commits either an indexed reference, a new-name literal, or an indexed-name literal, optionally inserting into the dynamic table, and emits the result through `NGHTTP2_HD_INFLATE_EMIT`. The parser supports partial input by storing `left`, `shift`, `state`, and Huffman decoder state between calls; `in_final` forces validation that the block ended on an acceptable boundary.

## Dependencies
- `nghttp2_hd.h` for exposed types and constants.
- `nghttp2_helper.h` and `nghttp2_int.h` for utility helpers and internal definitions.
- `nghttp2_debug.h` for detailed tracing.
- `nghttp2_hd_huffman.*` through declarations in the header for Huffman encode/decode.
- `nghttp2_buf.h` and `nghttp2_rcbuf.h` transitively for output sinks and reference-counted string storage.
- Standard headers `string.h`, `assert.h`, and `stdio.h`.

## Integration Points
- `nghttp2_frame.c` calls `nghttp2_hd_deflate_hd_bufs` when serializing HEADERS and PUSH_PROMISE.
- Public compatibility wrappers here serialize into flat buffers or vector buffers by wrapping them in `nghttp2_bufs`.
- Huffman routines in `nghttp2_hd_huffman.c` are an integral subcomponent of string emission and decoding.
- Dynamic table introspection getters support external or test-time visibility into compressor/decompressor state.

## Risks
- Error handling is sticky: once `ctx.bad` is set after a compression/decompression error, future calls fail with `NGHTTP2_ERR_HEADER_COMP`. That is correct but can surprise callers if they try to recover without reinitializing.
- Sensitive headers are treated specially but only by heuristics in `hd_deflate_decide_indexing` and `deflate_nv`; mistakes there could affect privacy or compression efficiency.
- The inflate state machine is complex and incremental, with many branches around partial integers, Huffman state, and table-size synchronization. Regression risk is concentrated here.
- Memory ownership crosses between rcbuf references, dynamic table entries, and temporary “keep” pointers used to preserve emitted values until `nghttp2_hd_inflate_end_headers`.
- The code allocates `left * 2 + 1` bytes for Huffman-decoded name/value buffers, assuming that bound is safe for decoded output; changing Huffman assumptions would require coordinated review.

## Test/Build Signals
- The header exports constants and helper functions explicitly “for unit test,” and this implementation contains multiple test-oriented wrappers such as `nghttp2_hd_emit_*` and `nghttp2_hd_decode_length`.
- Debug traces are dense around deflate/inflate transitions, table mutations, and failure points, which strongly suggests this file is diagnosed through stateful protocol tests.
- There are many protocol-boundary checks: integer overflow, invalid table-size update sequencing, out-of-range indices, header size limits, and Huffman terminal-state validation. These are strong targets for negative tests.
