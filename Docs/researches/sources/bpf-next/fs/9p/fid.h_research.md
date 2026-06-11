# Research: sources/bpf-next/fs/9p/fid.h

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/fid.h`
- Purpose: public fid helpers, including parent lookup, cloning, and mode augmentation for cache policy.
- Dependencies/integration: consumed by file, inode, xattr, ACL, and address-space code. Study note: `v9fs_fid_add_modes()` is where mount cache flags and open flags are collapsed into 9P per-fid cache behavior (`P9L_DIRECT`, `P9L_NOWRITECACHE`).
