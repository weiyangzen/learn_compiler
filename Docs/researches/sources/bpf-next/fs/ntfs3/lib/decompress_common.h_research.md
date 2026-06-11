# Research: sources/bpf-next/fs/ntfs3/lib/decompress_common.h

Source group: `group-003636-560543c4ae5d`
Grouped report: `Docs/researches/groups/group-003636-560543c4ae5d_research.md`

## `sources/bpf-next/fs/ntfs3/lib/decompress_common.h`
- Purpose: shared decompression support header for XPRESS/LZX, providing bitstream primitives, fast Huffman-symbol decode, and generic LZ77 match copying.
- Important symbols/config: `forceinline`, `FAST_UNALIGNED_ACCESS`, `WORDBYTES`, `struct input_bitstream`, `make_huffman_decode_table()`, `read_huffsym()`, and `lz_copy()`.
- Bitstream model: bits are consumed from little-endian 16-bit coding units but ordered high-to-low in `bitbuf`; helpers cleanly separate ensure/peek/remove/pop/read and allow literal-byte interleaving.
- Performance role: `lz_copy()` has architecture-gated fast paths for non-overlapping word copies and offset-1 run-length-style expansion; falls back to bytewise copying when necessary.
- Dependencies/integration: included by both decompressor implementations; depends only on kernel utility headers (`unaligned`, `slab`, `string`, types/compiler).
- Risks: fast paths intentionally overcopy up to a machine word, so callers must ensure output slack (`bufend`) exactly as documented; bitstream helpers return zero on truncated input, pushing some validation burden to callers.
- Study notes: this header is effectively the decompressor runtime; `read_huffsym()` plus `make_huffman_decode_table()` form the central decode contract.
