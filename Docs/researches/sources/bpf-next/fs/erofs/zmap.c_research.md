# Research: sources/bpf-next/fs/erofs/zmap.c

Source group: `group-003564-fafe221e8bf8`
Grouped report: `Docs/researches/groups/group-003564-fafe221e8bf8_research.md`

## `sources/bpf-next/fs/erofs/zmap.c`
- **Purpose:** Maps compressed EROFS file logical offsets to compressed extents/pclusters, for both legacy full/compact lcluster indexes and extent-based format.
- **Important symbols/config:** `z_erofs_map_blocks_iter()`, `z_erofs_fill_inode()`, `z_erofs_map_blocks_fo()`, `z_erofs_map_blocks_ext()`, `z_erofs_load_full_lcluster()`, `z_erofs_load_compact_lcluster()`, `z_erofs_get_extent_compressedlen()`, `z_erofs_get_extent_decompressedlen()`, `z_erofs_iomap_report_ops`. Uses per-inode compressed metadata fields like `z_advise`, `z_lclusterbits`, `z_algorithmtype[]`, `z_fragmentoff`, `z_tailextent_headlcn`.
- **Dependencies:** Consumes on-disk compressed map headers/index records/extents, metabuf readers, tracing, and superblock feature flags such as big pcluster support. Its outputs drive `zdata.c`.
- **Integration role:** This is the authoritative decoder of EROFS compressed layout metadata. It fills `struct erofs_map_blocks` with logical extent start/length, physical address/length, algorithm choice, and fragment/meta flags for read path and fiemap/iomap reporting.
- **Risks:** Dense format decoding with multiple legacy/feature variants makes corruption handling subtle: lookback distances, compacted-bit unpacking, head/nonhead transitions, fragment/tailpacking interactions, and algorithm/length sanity checks must all stay consistent.
- **Study notes:** Start from `z_erofs_map_blocks_iter()` and branch by layout: extents vs full/compact lcluster indexes. The sanity checker at the end is important because much of the earlier parsing trusts packed on-disk bitfields.
