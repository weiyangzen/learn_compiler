# Research: sources/bpf-next/fs/btrfs/zlib.c

Source group: `group-003550-f6aaa663d37b`
Grouped report: `Docs/researches/groups/group-003550-f6aaa663d37b_research.md`

## `sources/bpf-next/fs/btrfs/zlib.c`
- Purpose: zlib compression backend for Btrfs, including workspace allocation and bio/folio-based compression and decompression paths.
- Important symbols: `struct workspace`, `zlib_get_workspace()`, `zlib_alloc_workspace()`, `zlib_compress_bio()`, `zlib_decompress_bio()`, `zlib_decompress()`, and `btrfs_zlib_compress`.
- Configuration/hardware path: `need_special_buffer()` and `copy_data_into_buffer()` add an s390-specific path for DFLTCC hardware acceleration, requiring a larger temporary input buffer than a single folio/page.
- Dependencies: Linux zlib APIs, folio/bio helpers, Btrfs compression helpers (`btrfs_compress_filemap_get_folio`, `btrfs_alloc_compr_folio`, `btrfs_decompress_buf2page`), and filesystem geometry from `fs_info`.
- Integration role: provides one selectable compression implementation behind the common Btrfs compression workspace interface.
- Risks: many cleanup edges around mapped folios and output folios; the compressor aborts with `-E2BIG` on expansion heuristics and output-overrun checks; `zlib_decompress()` assumes single-sector bounded input/output; header parsing in decompression skips the zlib wrapper when the stream looks like raw deflate without preset dictionary.
