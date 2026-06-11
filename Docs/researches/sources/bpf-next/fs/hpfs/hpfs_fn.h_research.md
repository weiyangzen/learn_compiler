# Research: sources/bpf-next/fs/hpfs/hpfs_fn.h

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/hpfs_fn.h`
- Purpose: shared internal API and inline helpers for HPFS implementation files.
- Important symbols: runtime state structs `hpfs_inode_info` and `hpfs_sb_info`, `quad_buffer_head`, dirent/EA helper inlines, allocation and map prototypes, locking helpers `hpfs_lock/unlock/assert`, and time conversion helpers.
- Dependencies: VFS, buffer-head, block, mutex, unaligned-access headers, plus `hpfs.h`.
- Integration role: central internal contract binding all HPFS source files together.
- Risks/study notes: HPFS uses a single filesystem-wide mutex for most VFS operations, prioritizing simplicity over concurrency. Several helper macros/inlines (`CHKCOND`, `tstbits`, `copy_de`) encode assumptions that higher-level code depends on heavily.
