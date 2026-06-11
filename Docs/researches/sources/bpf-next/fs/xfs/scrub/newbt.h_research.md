# Research: sources/bpf-next/fs/xfs/scrub/newbt.h

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/newbt.h`
- Purpose: declarations and state structures for staged btree rebuild support.
- Important symbols: `struct xrep_newbt_resv`, `struct xrep_newbt`, initializer APIs, `xrep_newbt_alloc_blocks`, `xrep_newbt_add_extent`, `commit`, `cancel`, `claim_block`, `xrep_newbt_unused_blocks`.
- Dependencies/integration: consumed by repair modules such as inode-btree rebuilds and any future staged btree replacement logic.
- Risks/study notes: `xrep_newbt` combines both allocation policy and staging-root storage; callers must pick the correct initializer based on AG-vs-inode-vs-metadir ownership semantics.
