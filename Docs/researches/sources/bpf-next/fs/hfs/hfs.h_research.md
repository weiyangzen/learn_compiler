# Research: sources/bpf-next/fs/hfs/hfs.h

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/hfs.h`
- Purpose: small HFS-private header for directory iteration state.
- Important symbols: `struct hfs_readdir_data` stores an open-directory list node, owning `struct file *`, and last emitted `hfs_cat_key`.
- Dependencies/integration: included by `hfs_fs.h`; used by `dir.c` and catalog deletion logic to adjust `f_pos` when entries ahead of active iterators are removed.
- Risks/study notes: the cached key is part of the readdir stability contract, so mismatches between emitted order and deletion-side comparisons would desynchronize directory cursors.
