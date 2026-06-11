# Research: sources/bpf-next/fs/xfs/xfs_attr_item.h

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_attr_item.h`
- Purpose: type declarations for logged attr intents/dones and shared name/value payloads.
- Important symbols: `struct xfs_attri_log_nameval`, `struct xfs_attri_log_item`, `struct xfs_attrd_log_item`, `enum xfs_attr_defer_op`, `xfs_attr_defer_add`.
- Dependencies: XFS log-item infrastructure and `kvec`.
- Integration role: defines the kernel-side in-memory shape backing the attr defer/recovery code.
- Risks: comments note dual ownership/lifetime of name/value buffers between normal execution and recovery paths.
- Study notes: `new_name`/`new_value` are only meaningful for parent-pointer replace operations.
