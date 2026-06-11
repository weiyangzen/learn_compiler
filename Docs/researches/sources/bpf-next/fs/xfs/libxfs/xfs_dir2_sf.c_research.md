# Research: sources/bpf-next/fs/xfs/libxfs/xfs_dir2_sf.c

Source group: `group-003688-14b1133e6b90`
Grouped report: `Docs/researches/groups/group-003688-14b1133e6b90_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_sf.c`
- Purpose: implements shortform (in-inode, local-format) directories: entry sizing, inode/filetype encoding, create/lookup/add/remove/replace, conversion to/from block form, and verification.
- Important symbols/configuration: `xfs_dir2_sf_entsize`, `xfs_dir2_sf_nextentry`, `xfs_dir2_sf_get_ino` / `_put_ino`, `xfs_dir2_sf_get_ftype` / `_put_ftype` encode the variable layout; `xfs_dir2_block_sfsize` and `xfs_dir2_block_to_sf` convert block directories back inline; `xfs_dir2_sf_addname` chooses between easy append, hard hole insertion, or block conversion; `xfs_dir2_sf_toino4` / `_toino8` rewrite the whole fork when inode width changes.
- Dependencies: coupled to inode local-data helpers (`xfs_idata_realloc`, `xfs_init_local_fork`), directory geometry, and block-format helpers for conversion. Ftype support is conditional on `xfs_has_ftype`.
- Integration role: this is the smallest directory representation and the shrink target for block directories and some exchange-map postprocessing.
- Risks: shortform layout is densely packed and mutable-width (`i8count` controls 4-byte vs 8-byte inode storage); add/remove/replace paths can trigger full buffer rewrites and size/offset recalculation; conversion decisions depend on block-form fit estimates, not just inline byte count.
- Study notes: the key invariants are monotonic offsets, correct `i8count`, and exact `i_disk_size`; `xfs_dir2_sf_verify` mirrors those invariants and is useful as the mental model.
