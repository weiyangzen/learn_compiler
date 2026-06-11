# Research: sources/bpf-next/fs/adfs/dir.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/adfs/dir.c`
- Purpose: common directory support for ADFS: buffer management, copy helpers across block boundaries, locking, generic iteration, case-insensitive lookup, object-name fixups, and write-side update orchestration.
- Dependencies/integration: delegates actual on-disk format handling to `struct adfs_dir_ops`; exported dentry/file/inode ops use this layer for lookup and readdir. Risks/study notes: global `adfs_dir_rwsem` serializes directory access broadly; write paths can `bforget()` modified buffers on non-ENOENT failures to avoid persisting corrupt state.
