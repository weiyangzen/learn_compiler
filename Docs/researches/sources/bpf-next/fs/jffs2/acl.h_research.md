# Research: sources/bpf-next/fs/jffs2/acl.h

Source group: `group-003596-1fef3579c212`
Grouped report: `Docs/researches/groups/group-003596-1fef3579c212_research.md`

## `sources/bpf-next/fs/jffs2/acl.h`
- Purpose: declares JFFS2 ACL on-media structs and conditionally exposes ACL helper APIs.
- Important symbols: `struct jffs2_acl_entry`, `jffs2_acl_entry_short`, and `jffs2_acl_header` define the serialized record layout; conditional prototypes/stubs expose `jffs2_get_acl`, `jffs2_set_acl`, `jffs2_init_acl_pre`, and `jffs2_init_acl_post`.
- Dependencies/configuration: layout depends on JFFS2 integer types (`jint16_t`, `jint32_t`); `CONFIG_JFFS2_FS_POSIX_ACL` controls whether real functions or no-op/NULL macros are visible.
- Integration role: shared contract between ACL implementation and any JFFS2/VFS code wiring ACL operations into inode or superblock ops.
- Risks: these structs are effectively storage ABI, so field order/width matters; the `NULL` function-style macros in the disabled case mean callers must treat them as optional ops, not callable helpers.
- Study notes: compare this header with `acl.c` to see exactly which fields are present only for `ACL_USER`/`ACL_GROUP`.
