# Research: sources/bpf-next/fs/ntfs3/lib/lzx_decompress.c

Source group: `group-003636-560543c4ae5d`
Grouped report: `Docs/researches/groups/group-003636-560543c4ae5d_research.md`

## `sources/bpf-next/fs/ntfs3/lib/lzx_decompress.c`
- Purpose: in-kernel LZX decompressor for “System Compressed” NTFS files, specialized to the 32 KiB window size used there.
- Important symbols/config: many format constants define block types, code sizes, table bits, offset-slot geometry, and E8 postprocessing behavior; `struct lzx_decompressor` stores all Huffman tables/lens plus shared working space.
- Core flow: `lzx_read_codeword_lens()` delta/RLE-decodes codeword lengths using the precode; `lzx_read_block_header()` parses block type/size and refreshes the relevant Huffman tables or recent-offset queue; `lzx_decompress_block()` decodes literals/matches and maintains recent offsets; `lzx_decompress()` loops blocks and optionally runs `lzx_postprocess()` for CALL-target undo.
- Dependencies: built directly atop `decompress_common.h` helpers (`input_bitstream`, `make_huffman_decode_table()`, `read_huffsym()`, `lz_copy()`).
- Integration role: provides the heavier decompressor behind NTFS system compression support; `lzx_allocate_decompressor()`/`lzx_free_decompressor()` make decoder state reusable across calls.
- Risks: many invalid-input cases return `-1` only after partial output mutation; the format has tricky block-header alignment and repeat-offset semantics, so bugs here would show as silent data corruption rather than mount-time failures.
- Study notes: the recent-offset queue and aligned-offset block logic are the format-specific parts worth focusing on after understanding the shared Huffman helpers.
