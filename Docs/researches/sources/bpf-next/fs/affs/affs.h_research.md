# Research: sources/bpf-next/fs/affs/affs.h

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/affs.h`
Purpose: main internal AFFS header providing on-disk access macros, inode/sb in-memory structs, mount flags, helpers, and external declarations. Important symbols: `AFFS_HEAD/TAIL/...`, `struct affs_inode_info`, `struct affs_sb_info`, `AFFS_MOUNT_SF_*`, locking helpers, block-access wrappers, and exported function prototypes.
Dependencies: Linux VFS, buffer-heads, workqueues, `amigaffs.h`, and metadata-buffer helpers (`mapping_metadata_bhs`). Integration role: shared ABI between all AFFS implementation files.
Risks: heavy macro casting directly overlays on-disk blocks; correctness depends on block size and expected layout. Study notes: inode state includes extension-block caches (`i_lc`, `i_ac`, `i_ext_bh`), preallocation tracking, and metadata-buffer tracking; sb state includes delayed superblock flush machinery and symlink prefix/volume translation state.
