# Research: sources/bpf-next/fs/btrfs/compression.c

Source group: `group-003531-54785df7f919`
Grouped report: `Docs/researches/groups/group-003531-54785df7f919_research.md`

## `sources/bpf-next/fs/btrfs/compression.c`
- Purpose: core Btrfs compression/decompression implementation for read/write bios, compression workspace management, compressed folio caching, algorithm dispatch, and a heuristic that decides whether data is worth compressing.
- Important symbols/config:
  - `btrfs_compress_types[]`, `btrfs_compress_type2str()`, `btrfs_compress_is_valid_type()`, `btrfs_compress_str2level()` define user-visible algorithm naming and level parsing.
  - `alloc_compressed_bio()`, `btrfs_alloc_compressed_write()`, `btrfs_submit_compressed_write()`, `btrfs_submit_compressed_read()` build and submit compressed IO around `struct compressed_bio`.
  - `compr_pool`, `btrfs_alloc_compr_folio()`, `btrfs_free_compr_folio()` implement a shrinker-backed cache for order-0 compressed folios.
  - Workspace lifecycle is centralized in `alloc_workspace_manager()`, `btrfs_get_workspace()`, `btrfs_put_workspace()`, with per-type dispatch in `alloc_workspace()/get_workspace()/put_workspace()`.
  - Heuristic path uses `heuristic_ws`, `heuristic_collect_sample()`, `byte_set_size()`, `byte_core_set_size()`, `shannon_entropy()`, `btrfs_compress_heuristic()`.
- Dependencies:
  - Linux MM/block primitives (`bio`, `folio`, shrinker, PSI memstall, filemap, extent locking).
  - Btrfs extent mapping and IO state (`extent_map`, `extent_io_tree`, `btrfs_bio`, ordered extents).
  - Algorithm-specific backends exposed by `compression.h`: zlib/lzo/zstd workspace alloc/free and compress/decompress entrypoints.
- Integration role:
  - Bridges file-cache folios and on-disk compressed extents.
  - Read path: lookup extent map, allocate compressed buffer folios, optionally add readahead pages, submit IO, decompress into the original bio.
  - Write path: compress page-cache data into a compressed bio, later submit it via ordered extents and clear writeback on original folios.
  - Defrag/compression policy code can call `btrfs_compress_level_valid()` and the heuristic APIs.
- Risks:
  - Many `BUG()`/`ASSERT()` paths assume prior validation; bad metadata or wrong type propagation can escalate to fatal failures.
  - Workspace waiting logic never returns allocation failure by design; if preallocation failed, progress depends on eventual workspace availability.
  - Readahead for compressed extents is explicitly limited/disabled for subpage and `block_min_order` cases, so behavior differs by filesystem geometry.
  - `heuristic_collect_sample()` uses pagecache sampling and assumes pages exist and are readable; this is fast-path oriented, not a generic offline analyzer.
- Study notes:
  - Read `btrfs_submit_compressed_read()` together with `end_bbio_compressed_read()` and `btrfs_decompress_bio()` to understand the compressed read pipeline.
  - The “type 0” workspace is not a compressor; it is the heuristic workspace manager.
  - `btrfs_decompress_buf2page()` is the key helper for copying partial decompressed output into the caller’s original bio window.
