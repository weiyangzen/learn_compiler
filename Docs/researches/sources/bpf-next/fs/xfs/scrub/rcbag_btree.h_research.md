# Research: sources/bpf-next/fs/xfs/scrub/rcbag_btree.h

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/rcbag_btree.h`
- Purpose: declares on-disk/in-memory layout helpers and API for the refcount-bag btree.
- Important symbols: `RCBAG_MAGIC`, `struct rcbag_key`, `struct rcbag_rec`, address macros (`RCBAG_REC_ADDR`, etc.), sizing helpers, cursor APIs, and lookup/update/insert wrappers.
- Dependencies/integration: gated by `CONFIG_XFS_BTREE_IN_MEM`; otherwise only cache init/destroy stubs remain.
- Risks/study notes: comments explicitly note some layout macros are used by userspace, so these definitions are ABI-relevant even if kernel call sites look sparse.
