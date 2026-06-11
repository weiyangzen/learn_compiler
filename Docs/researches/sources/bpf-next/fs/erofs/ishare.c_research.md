# Research: sources/bpf-next/fs/erofs/ishare.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/ishare.c`
- Purpose: experimental page-cache sharing across inodes with identical content fingerprints.
- Important symbols: `erofs_ishare_fill_inode()`, `erofs_ishare_free_inode()`, `erofs_ishare_fops`, `erofs_real_inode()`, and anonymous mount `erofs_ishare_mnt`.
- Dependencies/integration: requires xattr-based fingerprint generation (`erofs_xattr_fill_inode_fingerprint()`), an anonymous EROFS mount for shared inodes, and alternative file ops that redirect reads/mmap/fadvise to a shared backing inode.
- Risks: dedup relies on fingerprint correctness plus identical `a_ops` and file size; mismatches are treated as warnings/failures. Sharedinode lists are protected by a spinlock and must remain consistent across inode teardown.
- Study notes: real user-visible files can point at a shared anonymous inode for page cache only; metadata and permissions still live on the original inode.
