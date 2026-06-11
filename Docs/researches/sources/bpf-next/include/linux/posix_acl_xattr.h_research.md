# Research: sources/bpf-next/include/linux/posix_acl_xattr.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/posix_acl_xattr.h`
Maps between in-kernel ACLs and xattr wire format. Key helpers are `posix_acl_xattr_size()`, `posix_acl_xattr_count()`, `posix_acl_from_xattr()`, `posix_acl_to_xattr()`, `posix_acl_xattr_name()`, and `posix_acl_type()`. Integration is between filesystem xattr handlers and ACL core; study notes are that size/count validation is strict, the access/default ACL names are hard-coded ABI strings, and `posix_acl_from_xattr()` is unavailable without `CONFIG_FS_POSIX_ACL`.
