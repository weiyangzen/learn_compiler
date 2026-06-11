# Research: sources/bpf-next/fs/adfs/adfs.h

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/adfs/adfs.h`
- Purpose: central ADFS internal header defining in-memory inode/superblock/directory structures, permission bits, object records, map helpers, and exported internal APIs.
- Dependencies/integration: all ADFS implementation files depend on it; `ADFS_SB()` and `ADFS_I()` are the key state accessors. Study note: `s_dir` in `struct adfs_sb_info` is the runtime dispatch point between F and F+ directory formats.
