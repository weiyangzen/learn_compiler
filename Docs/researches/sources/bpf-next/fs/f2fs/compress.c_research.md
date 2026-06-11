# Research: sources/bpf-next/fs/f2fs/compress.c

Source group: `group-003576-e828d4d487f3`
Grouped report: `Docs/researches/groups/group-003576-e828d4d487f3_research.md`

## `sources/bpf-next/fs/f2fs/compress.c`
- Purpose: F2FS filesystem-level compression subsystem, covering cluster assembly, backend dispatch, write-time compression, read-time decompression, cacheing of compressed pages, and memory-pool/cache setup.
- Important symbols: `struct f2fs_compress_ops` abstracts algorithm backends; implemented backends here are LZO, LZO-RLE, LZ4/LZ4HC, and ZSTD, each with init/compress/decompress hooks and optional level validation. `f2fs_compress_pages()` and `f2fs_decompress_cluster()` are the core codec drivers.
- Data model: files are processed in clusters (`cluster_idx`, `cluster_size`, `log_cluster_size`); helpers such as `offset_in_cluster()`, `cluster_idx()`, `f2fs_cluster_can_merge_page()`, and `f2fs_sanity_check_cluster()` enforce cluster structure. `COMPRESS_ADDR` marks compressed clusters in data-node mappings.
- Write path: `f2fs_write_multi_pages()` decides whether a full cluster can be compressed; if yes it builds compressed pages and writes them through `f2fs_write_compressed_pages()`, otherwise it falls back to `f2fs_write_raw_pages()`. Overwrite/truncate paths use `f2fs_prepare_compress_overwrite()` and `f2fs_truncate_partial_cluster()`.
- Read path: compressed data pages complete through `f2fs_end_read_compressed_page()`, which triggers `f2fs_decompress_cluster()` once the full compressed cluster has arrived. Optional checksum verification and fs-verity verification are integrated before pages are marked uptodate.
- Memory/caching: uses a page mempool (`compress_page_pool`), per-sb page-array slab, `cic_entry_slab`/`dic_entry_slab`, `vm_map_ram` mappings for contiguous buffers, and an optional compressed-page cache via `COMPRESS_MAPPING()` and `f2fs_cache_compressed_page()`.
- Risks: many failure-sensitive transitions exist around page ownership, writeback state, bounce-page encryption, late freeing from worker context, and cluster/block mapping updates. Corruption checks are present for compressed length, checksum, and cluster layout, and several failures promote fsck-required state.
- Study notes: follow the lifecycle of `compress_ctx` versus `decompress_io_ctx`; that split explains most ownership rules. The fastest route through the file is backend table -> `f2fs_write_multi_pages()` -> `f2fs_write_compressed_pages()` for write-side, then `f2fs_end_read_compressed_page()` -> `f2fs_decompress_cluster()` -> `f2fs_decompress_end_io()` for read-side.
