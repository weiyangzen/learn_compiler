# Research: sources/bpf-next/fs/attr.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/attr.c`
Purpose: generic VFS setattr permission checking and attribute application helpers. Important exported routines are `setattr_prepare()`, `inode_newsize_ok()`, `setattr_copy()`, `may_setattr()`, and `notify_change()`, plus the setuid/setgid drop helpers that understand idmapped mounts. Integration role is central VFS policy enforcement before filesystem-specific `->setattr`; study notes: this file mixes capability logic, timestamp normalization, delegation breaking, overflow checks for uid/gid mappings, and security hooks, so regressions here are cross-filesystem and security-sensitive.
