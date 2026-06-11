# Research: sources/bpf-next/fs/9p/vfs_dir.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/vfs_dir.c`
- Purpose: directory iteration and release logic for legacy and dotl protocols.
- Dependencies/integration: uses per-fid `rdir` buffers, `p9_client_read()` for legacy directory streams, and `p9_client_readdir()` for dotl. Risks/study notes: readdir parsing is protocol-specific; `v9fs_dir_release()` also handles writeback flushes and FS-Cache cookie unuse, so it is more than a simple close path.
