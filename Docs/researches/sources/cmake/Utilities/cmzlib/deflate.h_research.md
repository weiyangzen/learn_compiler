# Research: sources/cmake/Utilities/cmzlib/deflate.h

## Purpose
`deflate.h` is the internal contract for the DEFLATE encoder. It defines the private compression state, tree-related structures and constants, window/hash macros, and the internal tree APIs consumed by `deflate.c` and companion tree code.

## Important APIs/data structures
- Core constants: `LENGTH_CODES`, `LITERALS`, `L_CODES`, `D_CODES`, `BL_CODES`, `HEAP_SIZE`, `MAX_BITS`, `Buf_size`.
- Stream status constants: `INIT_STATE`, optional `GZIP_STATE`, `EXTRA_STATE`, `NAME_STATE`, `COMMENT_STATE`, `HCRC_STATE`, `BUSY_STATE`, `FINISH_STATE`.
- Huffman/tree structs:
  - `ct_data` stores either frequency/code and parent/length.
  - `tree_desc` ties a dynamic tree to its static descriptor and current max code.
- Match dictionary types: `Pos`, `Posf`, `IPos`.
- Main private encoder struct: `deflate_state`, which contains:
  - Stream linkage and pending output fields.
  - Wrapper/gzip metadata fields.
  - Sliding window and hash-chain storage.
  - Match-search heuristics and current match positions.
  - Dynamic Huffman trees, heap, depth array, symbol/literal buffers, bit buffer, and high-water marker.
- Internal tree function declarations: `_tr_init()`, `_tr_tally()`, `_tr_flush_block()`, `_tr_flush_bits()`, `_tr_align()`, `_tr_stored_block()`.
- Inline tally macros: `_tr_tally_lit()` and `_tr_tally_dist()`.

## Control flow
- This header does not execute logic itself, but it encodes the state machine boundaries used by `deflate.c`: header-writing states, busy compression, and finish state.
- The `deflate_state` layout reflects the encoder pipeline order:
  - wrapper/header bookkeeping,
  - LZ77 window and hash search,
  - Huffman frequency accumulation,
  - bit-level pending output.
- The tally macros inline symbol recording and frequency updates so block compressors in `deflate.c` can emit literals and matches without function-call overhead.

## Dependencies
- Includes `zutil.h`, pulling in zlib core types (`z_streamp`, `Bytef`, `uInt`, `ulg`, allocator macros, utility functions).
- References `gz_headerp` from public zlib headers for gzip header emission support.
- Declares functions implemented in tree-related sources outside this file.

## Integration points
- `deflate.c` is the primary consumer; it depends on nearly every field in `deflate_state`.
- Tree-generation and bitstream-emission code uses the Huffman-specific arrays and descriptor fields defined here.
- `gzwrite.c` integrates indirectly through `deflate.c`, especially for gzip wrapping behavior and compression parameter changes.
- Any build option toggling gzip support or memory layout (`NO_GZIP`, `LIT_MEM`) changes the ABI of the private state and must stay consistent across all cmzlib compilation units.

## Risks
- This is explicitly not a public header. Any external inclusion would tightly couple callers to unstable implementation details.
- The state struct is densely packed with invariants across multiple subsystems; field reorderings or macro changes can silently break compression logic.
- `LIT_MEM` changes buffer representation between split literal/distance arrays and a packed symbol buffer; mixed-object builds would be unsafe.
- Constants such as `MAX_BITS`, `Buf_size`, and `MIN_LOOKAHEAD` are assumed by optimized code paths in `deflate.c`; altering them requires deeper algorithm review.

## Test/build signals
- Build flags `NO_GZIP` and `LIT_MEM` directly affect available states, macros, and memory layout.
- The file exposes numerous comments documenting intended invariants, such as window organization, buffer-size rationale, and counter width assumptions; those comments are strong signals for targeted regression tests when changing memory strategy.
- `_tr_tally_*` macro correctness is observable indirectly through compressed stream validity and compression ratio behavior, making encoder round-trip tests important after edits here.
