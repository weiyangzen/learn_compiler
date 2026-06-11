# Research: sources/bpf-next/include/linux/posix_acl.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/posix_acl.h`
Defines in-kernel POSIX ACL objects (`posix_acl`, `posix_acl_entry`), refcounted lifetime helpers, iteration macro, cache helpers, and VFS/filesystem ACL APIs. Dependencies include slab, RCU, refcounting, inode/dentry/idmap types, and `CONFIG_FS_POSIX_ACL`; the flexible-array object is intentionally structured with `struct_group_tagged` and a static layout assertion. Integration role is filesystem permission mediation, inode ACL caching, xattr-backed ACL persistence, and mode/ACL transformations; risks are refcount/RCU misuse and relying on stubbed success paths when ACL support is compiled out.
