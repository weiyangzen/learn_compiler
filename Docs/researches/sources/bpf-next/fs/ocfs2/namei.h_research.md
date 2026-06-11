# Research: sources/bpf-next/fs/ocfs2/namei.h

Source group: `group-003645-6087a2514463`
Grouped report: `Docs/researches/groups/group-003645-6087a2514463_research.md`

## `sources/bpf-next/fs/ocfs2/namei.h`
Purpose: small public header for namei/orphan helpers and directory inode operations.

Important symbols/configuration:
- `OCFS2_DIO_ORPHAN_PREFIX` / `_LEN` define the namespace prefix for direct-IO orphan entries.
- Exports `ocfs2_dir_iops`.
- Declares orphan lifecycle helpers: `ocfs2_orphan_del()`, `ocfs2_create_inode_in_orphan()`, `ocfs2_add_inode_to_orphan()`, `ocfs2_del_inode_from_orphan()`, `ocfs2_mv_orphaned_inode_to_new()`.

Dependencies:
- Uses `struct ocfs2_super`, `handle_t`, `struct inode`, `struct buffer_head`, `struct dentry`; consumers need OCFS2 core and JBD2-visible types.

Integration role:
- Defines the cross-file interface for orphan-directory management used outside `namei.c`.
- Encodes the special DIO orphan naming convention shared with on-disk cleanup paths.

Risks:
- The DIO prefix length constant must stay consistent with naming code in `namei.c`.
- These APIs expose lock-sensitive routines; callers must obey documented expectations such as passing locked orphan dirs where required.

Study notes:
- Pair this with `ocfs2_orphan_add()` / `ocfs2_orphan_del()` in `namei.c` to understand which operations are intentionally exported.
