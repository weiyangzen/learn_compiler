# Research: sources/bpf-next/fs/ntfs3/lznt.c

Source group: `group-003636-560543c4ae5d`
Grouped report: `Docs/researches/groups/group-003636-560543c4ae5d_research.md`

## `sources/bpf-next/fs/ntfs3/lznt.c`
- Purpose: NTFS LZNT1 compressor/decompressor implementation for 4 KiB chunks, including both “standard” hashed matching and slower exhaustive matching.
- Important symbols/config: `LZNT_CHUNK_SIZE` is fixed at 0x1000; `struct lznt` holds match context and optional hash table; `s_max_len[]` and `s_max_off[]` encode the sliding format-dependent match encoding thresholds.
- Compression flow: `compress_chunk()` emits either literal bytes or packed `(offset,len)` pairs under 8-bit control bytes, falling back to uncompressed chunk storage when compression is not worthwhile; `compress_lznt()` iterates chunks and detects all-zero input as a special return value.
- Match search: `longest_match_std()` uses a two-entry rolling hash bucket for speed; `longest_match_best()` scans prior data exhaustively for better compression at much higher CPU cost; `get_lznt_ctx(level)` chooses mode.
- Decompression flow: `decompress_chunk()` interprets control bytes and backreferences; `decompress_lznt()` walks chunk headers, handles compressed/uncompressed chunks, pads partial final chunks with zeros, and returns produced length.
- Integration role: separate from XPRESS/LZX “system compression”; this is the native NTFS compression algorithm used for ordinary NTFS compressed file data.
- Risks: format handling is dense and bound-sensitive; `compress_chunk()` uses a `last` pointer to decide when compressed representation no longer fits, and off-by-one mistakes here would be serious; decompression tolerates zero-padding semantics that are NTFS-specific.
- Study notes: this file is self-contained and useful for understanding classic NTFS compression, especially the chunk header meanings (`0xB000` compressed vs `0x3FFF` uncompressed pattern).
