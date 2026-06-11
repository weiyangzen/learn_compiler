# Research: sources/bpf-next/fs/xfs/scrub/inode_repair.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/inode_repair.c`
- Purpose: repairs inode records, first by making the raw on-disk dinode pass verifiers, then by fixing live in-core inconsistencies and reconnecting bookkeeping such as the unlinked list.
- Important symbols: `struct xrep_inode`, setup `xrep_setup_inode`, raw-buffer repair flow `xrep_dinode_*` family, mode recovery via full-directory scan `xrep_dinode_find_mode`, rmap-based fork/block counting, fork zapping/reset helpers, live inode fixes (`xrep_inode_blockcounts`, `_ids`, `_timestamps`, `_flags`, `_pptr`, `_unlinked`), and top-level `xrep_inode`.
- Dependencies/integration: uses rmap scans across all AGs and rtgroups, directory walking for ftype inference, inode cluster buffer surgery, quota recheck forcing, attr-fork creation for parent pointers, reflink flag clearing, and defer completion.
- Risks/study notes: this file makes explicit policy choices with security/usability impact: bad mode becomes a root-owned regular file fallback; zapped attr/data forks can discard ACLs or mappings pending later specialized repair; directory/symlink salvage may reduce contents to minimal placeholders. `-EBUSY` during mode discovery is treated as a partial, retryable condition.
