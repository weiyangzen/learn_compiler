# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_hd_huffman.c

## Purpose
This file implements HPACK Huffman string encoding and decoding for nghttp2. It provides the low-level bitstream routines used by the HPACK deflater/inflater to compress header names and values when that representation is shorter or when a peer sends Huffman-encoded literals.

## Important APIs/Data Structures
- `nghttp2_hd_huff_encode_count`: sums symbol bit lengths from `huff_sym_table` and returns the encoded byte count after EOS-style padding.
- `nghttp2_hd_huff_encode`: writes Huffman codes into an `nghttp2_bufs` sink, batching 32-bit chunks when there is enough current-buffer capacity and otherwise falling back to byte-at-a-time writes through `nghttp2_bufs_addb`.
- `nghttp2_hd_huff_decode_context_init`: resets the decoder finite-state machine to the accepted start state.
- `nghttp2_hd_huff_decode`: nibble-walks `huff_decode_table`, emits symbols into a destination `nghttp2_buf`, updates the saved FSM state, and rejects invalid final states with `NGHTTP2_ERR_HEADER_COMP`.
- `nghttp2_hd_huff_decode_failure_state`: reports whether the decoder reached the special failure state.

## Control Flow
Encoding iterates source bytes, appends each symbol code into a 64-bit shift register, flushes full words or bytes as enough bits accumulate, and emits a final padded byte if trailing bits remain. Decoding iterates over each source byte in two 4-bit steps, using the current FSM state plus nibble value to select the next decode-table entry. Whenever a transition carries `NGHTTP2_HUFF_SYM`, the decoded symbol is appended to the output buffer. The context retains the current state across calls so higher-level code can decode fragmented input incrementally and only validate acceptance when `final` is set.

## Dependencies
- `nghttp2_hd_huffman.h` for decoder state types and table declarations.
- `nghttp2_hd.h` for buffer APIs and nghttp2 error codes.
- `nghttp2_net.h` for `htonl` in the fast-path word write.
- Standard headers `string.h`, `assert.h`, and `stdio.h`.

## Integration Points
- `nghttp2_hd.c` calls `nghttp2_hd_huff_encode_count`, `nghttp2_hd_huff_encode`, `nghttp2_hd_huff_decode_context_init`, `nghttp2_hd_huff_decode`, and `nghttp2_hd_huff_decode_failure_state` as part of HPACK literal processing.
- The actual symbol and decode tables are declared in the header and defined elsewhere in the bundled nghttp2 sources.

## Risks
- Decoder correctness depends on the externally defined `huff_decode_table`; a mismatch between tables and this traversal logic would corrupt header decoding.
- The decoder writes directly into `buf->last` without local capacity checks, so callers must preallocate sufficient output space.
- Fragmented-input support relies on stateful continuation; misuse of the decode context across header boundaries would produce subtle failures.

## Test/Build Signals
- The split between count, encode, incremental decode, and failure-state queries suggests unit tests can cover round trips, partial input, invalid terminal padding, and malformed sequences independently.
- The fast-path and slow-path encoding branches are structurally different, so buffer-capacity-sensitive tests are useful here.
