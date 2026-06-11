# Research: sources/bpf-next/fs/jffs2/xattr_user.c

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jffs2/xattr_user.c`
- Purpose: defines the user-xattr handler wrapper for JFFS2. `jffs2_user_getxattr()` and `jffs2_user_setxattr()` forward to the generic implementation with `JFFS2_XPREFIX_USER`.
- Dependencies/integration/risk: exported as `jffs2_user_xattr_handler` with `XATTR_USER_PREFIX` and no custom list filter. The file is intentionally thin; study the core set/get/list behavior in `xattr.c` for real semantics and error cases.
