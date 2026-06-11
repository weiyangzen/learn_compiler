# Research: sources/bpf-next/fs/jffs2/xattr_trusted.c

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jffs2/xattr_trusted.c`
- Purpose: defines the trusted-xattr handler wrapper for JFFS2. `jffs2_trusted_getxattr()` and `jffs2_trusted_setxattr()` just bind `JFFS2_XPREFIX_TRUSTED` to the generic core, and `jffs2_trusted_listxattr()` gates visibility with `capable(CAP_SYS_ADMIN)`.
- Dependencies/integration/risk: integrates through `const struct xattr_handler jffs2_trusted_xattr_handler` with `XATTR_TRUSTED_PREFIX`. Risk is minimal here; correctness mostly depends on the shared core in `xattr.c` and kernel capability semantics.
