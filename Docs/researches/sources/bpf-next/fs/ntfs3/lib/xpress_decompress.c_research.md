# Research: sources/bpf-next/fs/ntfs3/lib/xpress_decompress.c

Source group: `group-003636-560543c4ae5d`
Grouped report: `Docs/researches/groups/group-003636-560543c4ae5d_research.md`

## `sources/bpf-next/fs/ntfs3/lib/xpress_decompress.c`
- Purpose: in-kernel XPRESS Huffman decompressor for NTFS “System Compressed” files.
- Important symbols/config: fixed `XPRESS_NUM_SYMBOLS`, `XPRESS_MAX_CODEWORD_LEN`, `XPRESS_MIN_MATCH_LEN`, and `XPRESS_TABLEBITS`; `struct xpress_decompressor` contains one decode table, one lens array, and working space.
- Core flow: `xpress_decompress()` reads 4-bit packed codeword lengths from the front of the compressed buffer, builds the Huffman table, then decodes a stream of literals and matches; match symbols embed both `log2_offset` and base length, with extension bytes/u16s for long matches.
- Dependencies/integration: much simpler than LZX, but uses the same shared Huffman and LZ copy helpers; exported through `lib.h`.
- Risks: input truncation is handled by falling into the `invalid` path, but decode depends on bitstream helpers that zero-fill missing bits, so malformed input may not fail until later bounds checks.
- Study notes: this is the easier decompressor to read first; it is a compact example of how `make_huffman_decode_table()` and `read_huffsym()` are intended to be used.
