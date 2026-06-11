# Research: sources/bpf-next/fs/autofs/expire.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/autofs/expire.c`
Purpose: autofs expiry selection and execution for direct, indirect, tree, and leaf-style mounts. Important symbols are `autofs_can_expire()`, `autofs_mount_busy()`, `autofs_expire_direct()`, `autofs_expire_indirect()`, `autofs_expire_wait()`, and `autofs_do_expire_multi()`, all driven by per-dentry and superblock timeout state. Integration role is to coordinate with mount traversal, daemon notifications via `autofs_wait()`, and dentry flags in `autofs_info`; main risks are race avoidance using `WANT_EXPIRE`/`EXPIRING`, reliance on dentry refcounts as busy heuristics, and the different semantics of forced vs immediate expiry.
