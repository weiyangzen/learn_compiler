# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_hd_huffman.h

## Purpose
This header declares the HPACK Huffman decoding state representation and the symbol/decode tables used by nghttp2’s Huffman codec. It is the type-level contract between the HPACK core and the Huffman implementation.

## Important APIs/Data Structures
- `nghttp2_huff_decode_flag`: bit flags embedded in decoder states, with `NGHTTP2_HUFF_ACCEPTED` for legal terminal states and `NGHTTP2_HUFF_SYM` for symbol-emitting transitions.
- `nghttp2_huff_decode`: table entry containing the next FSM state plus an optional emitted symbol.
- `huff_decode_table_type` and `extern const nghttp2_huff_decode huff_decode_table[][16]`: nibble-indexed DFA table declaration.
- `nghttp2_hd_huff_decode_context`: persistent decoder state used across incremental decode calls.
- `nghttp2_huff_sym` and `extern const nghttp2_huff_sym huff_sym_table[]`: encoder-side codebook entries storing code length and bit pattern.

## Control Flow
The header reveals a DFA-based decoding strategy rather than a tree walk: each nibble lookup returns a new state and possibly a symbol. The context object stores only `fstate`, so higher-level code can pause and resume Huffman decoding across fragmented buffers. Encoding consults the symbol table directly by input byte value.

## Dependencies
- `<nghttp2/nghttp2.h>` for basic integer types and build integration.
- Optional `config.h`.

## Integration Points
- `nghttp2_hd_huffman.c` implements encode/decode logic against these declarations.
- `nghttp2_hd.h` includes this header and republishes Huffman operations as part of the HPACK API layer.

## Risks
- The comments describe a special terminal failure node and packed flag bits inside `fstate`, so any table-generation bug would affect both correctness and error detection.
- Because the tables are extern declarations, link-time consistency with their generated definitions is essential.

## Test/Build Signals
- The explicit DFA description and exported tables imply testability at both the table level and the API level.
- Build issues would surface quickly if table definitions drifted from these declarations, since the codec depends on exact struct layout and array shape.
