# Research: sources/bpf-next/fs/xfs/libxfs/xfs_exchmaps.c

Source group: `group-003688-14b1133e6b90`
Grouped report: `Docs/researches/groups/group-003688-14b1133e6b90_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_exchmaps.c`
- Purpose: implements deferred exchange of file or attr-fork mappings between two inodes, including estimation, per-step extent swaps, quota/rmap/bmbt reservation modeling, reflink/extent-count flag management, and post-op conversion back to shortform where possible.
- Important symbols/configuration: `struct xfs_exchmaps_adjacent` supports estimation by simulating neighboring mappings; `xfs_exchmaps_check_forks` rejects local-format forks; `xfs_exchmaps_find_mappings` walks both forks, optionally skipping unwritten/hole regions from inode1 when `XFS_EXCHMAPS_INO1_WRITTEN` is set; `xfs_exchmaps_one_step` does the unmap/remap swap; `xfs_exchmaps_finish_one` drives deferred progress and post-op cleanup; `xfs_exchmaps_estimate` / `_estimate_overhead` bound exchange count, extent-count growth, and reservation needs; `xfs_exchange_mappings` queues the intent.
- Dependencies: deep integration with bmap, defer ops, transaction/quota logging, reflink/COW state, attr leaf helpers, directory block-to-shortform conversion, remote symlink truncation/read, and errortag injection via `XFS_ERRTAG_EXCHMAPS_FINISH_ONE`.
- Integration role: general-purpose infrastructure for block-range exchange, but this file explicitly knows how to restore higher-level inode fork encodings after raw mapping swaps, including attrs, directories, and symlinks.
- Risks: the code assumes both forks are flushed and exclusively ILOCKed so bmapi reads never return delalloc; estimation of extent-count delta is conservative but complex; attr/dir/symlink shortform restoration is format-specific and can fail after the mapping work has completed, which is why the intent tracks post-op flags.
- Study notes: separate the workflow into four phases: request validation, reservation estimation, deferred mapping exchange, and post-op normalization. The directory/symlink conversion helpers near the middle are the bridge from low-level extent swapping back to inode-format semantics.
