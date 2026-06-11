# Research: sources/bpf-next/fs/ocfs2/acl.c

Source group: `group-003637-db64a674b0af`
Grouped report: `Docs/researches/groups/group-003637-db64a674b0af_research.md`

## `sources/bpf-next/fs/ocfs2/acl.c`
- Purpose: POSIX ACL implementation for OCFS2, storing ACLs in xattrs and keeping inode mode synchronized with ACL state.
- Important symbols/functions: `ocfs2_acl_from_xattr()` / `ocfs2_acl_to_xattr()` translate between on-disk xattr bytes and `struct posix_acl`; `ocfs2_get_acl_nolock()` fetches ACL xattrs by OCFS2 xattr index; `ocfs2_acl_set_mode()` journals mode/ctime updates into the dinode; `ocfs2_set_acl()` persists ACL xattrs; `ocfs2_iop_get_acl()`, `ocfs2_iop_set_acl()`, `ocfs2_acl_chmod()`, and `ocfs2_init_acl()` are the VFS-facing entry points.
- Dependencies/integration: depends on OCFS2 inode locks, xattr code, journaling, transaction handles, buffer-head based dinode access, and VFS POSIX ACL helpers.
- Risks and study notes: lock/transaction ownership is split across helper layers (`handle` and `di_bh` may be supplied or created internally); inode mode is updated separately from ACL xattr persistence; the conversion code sizes entries using `struct posix_acl_entry` while casting buffers to `struct ocfs2_acl_entry`, so layout compatibility is assumed rather than asserted here.
