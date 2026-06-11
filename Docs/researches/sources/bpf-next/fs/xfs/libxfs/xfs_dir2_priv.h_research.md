# Research: sources/bpf-next/fs/xfs/libxfs/xfs_dir2_priv.h

Source group: `group-003688-14b1133e6b90`
Grouped report: `Docs/researches/groups/group-003688-14b1133e6b90_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_priv.h`
- Purpose: private internal interface for dir2/dir3 directory code, exposing shared in-core header abstractions, prototypes, and size/hash helpers used across block/data/leaf/node/shortform implementations.
- Important symbols/configuration: `struct xfs_dir3_icleaf_hdr` and `struct xfs_dir3_icfree_hdr` abstract v2/v3 on-disk layout differences; inline helpers `xfs_dir2_data_unusedsize` and `xfs_dir2_data_entsize` centralize alignment and optional ftype sizing; declarations cover all format transitions and lookup/add/remove/replace paths.
- Dependencies: depends on many filesystem types defined elsewhere (`xfs_mount`, `xfs_da_args`, `xfs_buf`, directory structs) and on feature queries like `xfs_has_ftype`.
- Integration role: this header is the contract that lets the directory-format-specific C files call each other without exposing these internals publicly.
- Risks: `xfs_dir2_data_entsize` is layout-critical for every verifier and offset/tag computation; any mismatch between declared in-core abstractions and on-disk layout rules would break all format handlers.
- Study notes: this file is a good map of the directory subsystem; start here to identify which translation, verification, conversion, and logging helpers belong to each format.
