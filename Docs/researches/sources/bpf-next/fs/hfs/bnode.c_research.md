# Research: sources/bpf-next/fs/hfs/bnode.c

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/hfs/bnode.c`
- Purpose: HFS B-tree node cache, page-backed I/O helpers, validation, hashing, creation/loading, unlinking, and refcounted lifetime management.
- Important symbols/config: offset/length guards, node accessors `hfs_bnode_read/write/clear/copy/move`, debug `hfs_bnode_dump()`, topology update `hfs_bnode_unlink()`, cache/hash helpers `hfs_bnode_findhash()`, `hfs_bnode_find()`, `hfs_bnode_create()`, `hfs_bnode_get()/put()`, and page-backed constructor `__hfs_bnode_create()`.
- Dependencies/integration/risk/study notes: depends on page cache, tree hash locking, and B-tree metadata layout; validation is defensive and turns malformed nodes into `-EIO`, while several write-like helpers assume node/page layout carefully enough that multi-page node correctness is a key study point; follow hash lookup -> page load -> descriptor validation -> refcounted release.
