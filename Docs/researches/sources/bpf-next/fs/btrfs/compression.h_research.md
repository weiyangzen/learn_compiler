# Research: sources/bpf-next/fs/btrfs/compression.h

Source group: `group-003531-54785df7f919`
Grouped report: `Docs/researches/groups/group-003531-54785df7f919_research.md`

## `sources/bpf-next/fs/btrfs/compression.h`
- Purpose: public compression interface and shared structs/constants for Btrfs compression code.
- Important symbols/config:
  - Size limits: `BTRFS_MAX_COMPRESSED`/`_PAGES`, `BTRFS_MAX_UNCOMPRESSED`, `BTRFS_COMPRESSION_CHUNK_SIZE`, `BTRFS_ZLIB_DEFAULT_LEVEL`.
  - `struct compressed_bio`: ties file-range metadata, compression type, writeback state, original bio, and embedded `struct btrfs_bio`.
  - `struct workspace_manager`: idle workspace list, count tracking, waitqueue.
  - `struct btrfs_compress_levels`: per-algorithm min/max/default level metadata.
  - Inline helpers: `cb_to_fs_info()`, `btrfs_calc_input_length()`, `cleanup_compressed_bio()`.
- Dependencies:
  - Pulls in Btrfs bio/fs/inode types and Linux MM/list/waitqueue headers.
  - Declares backend-specific zlib/lzo/zstd interfaces used by `compression.c`.
- Integration role:
  - Defines the ABI between generic compression flow and algorithm-specific backends.
  - Exposes APIs used by writeback, read IO, inline extent decompression, mount-option parsing, and defrag/compression callers.
- Risks:
  - `cleanup_compressed_bio()` assumes every folio attached to the bio was allocated through `btrfs_alloc_compr_folio()`.
  - Level validation is separate from level parsing/clamping; callers must choose whether they want strict rejection or silent normalization.
- Study notes:
  - The header makes the layering explicit: generic Btrfs code calls `btrfs_compress_bio()`/`btrfs_submit_compressed_read()`, while concrete codecs stay behind the function declarations here.
  - `BTRFS_NR_WORKSPACE_MANAGERS` equals compression types because heuristic workspaces reuse slot 0.
