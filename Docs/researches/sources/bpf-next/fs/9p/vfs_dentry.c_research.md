# Research: sources/bpf-next/fs/9p/vfs_dentry.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/vfs_dentry.c`
- Purpose: dentry operations for cached and uncached 9P mounts, including release of associated fids and revalidation of cached metadata.
- Dependencies/integration: cached mode uses `d_revalidate`/`d_weak_revalidate` to refresh invalidated inodes through fid lookups; both dentry-op tables coordinate with `rename_sem` via unalias lock hooks. Risks/study notes: `d_fsdata` is treated as an hlist head of fids, so release semantics here are essential to avoiding fid leaks.
