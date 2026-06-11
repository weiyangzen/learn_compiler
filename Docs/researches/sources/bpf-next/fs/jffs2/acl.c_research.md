# Research: sources/bpf-next/fs/jffs2/acl.c

Source group: `group-003596-1fef3579c212`
Grouped report: `Docs/researches/groups/group-003596-1fef3579c212_research.md`

## `sources/bpf-next/fs/jffs2/acl.c`
- Purpose: POSIX ACL serialization/deserialization and VFS/xattr glue for JFFS2.
- Important symbols: `jffs2_acl_size()` / `jffs2_acl_count()` compute on-media layout; `jffs2_acl_from_medium()` and `jffs2_acl_to_medium()` convert between JFFS2 ACL records and `struct posix_acl`; `jffs2_get_acl()` / `jffs2_set_acl()` bridge VFS ACL ops to `do_jffs2_getxattr()` / `do_jffs2_setxattr()`; `jffs2_init_acl_pre()` / `post()` split inode-create ACL setup into cache-first then persistence.
- Dependencies/configuration: depends on `linux/posix_acl_xattr.h`, xattr helpers, UID/GID namespace conversion, JFFS2 xprefix constants, and `CONFIG_JFFS2_FS_POSIX_ACL` build gating from `acl.h`/Makefile.
- Integration role: attaches JFFS2 to generic VFS ACL handling while storing ACLs as JFFS2 extended attributes.
- Risks: medium-format parsing is size-sensitive and rejects malformed layouts; `jffs2_set_acl()` may mutate inode mode via `jffs2_do_setattr()` before storing ACL xattrs; `jffs2_init_acl_post()` reads cached ACL pointers from the inode and assumes pre-stage initialization happened correctly.
- Study notes: the on-media format has a short-entry optimization for the first four ACL tag kinds; watch the distinction between access ACL mode updates and default ACL directory-only behavior.
