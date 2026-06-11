# Research: sources/bpf-next/fs/erofs/xattr.h

Source group: `group-003564-fafe221e8bf8`
Grouped report: `Docs/researches/groups/group-003564-fafe221e8bf8_research.md`

## `sources/bpf-next/fs/erofs/xattr.h`
- **Purpose:** Small interface header for EROFS xattr/ACL helpers with config-dependent stubs.
- **Important symbols/config:** Declares `erofs_xattr_handlers`, `erofs_xattr_prefixes_init/cleanup()`, `erofs_listxattr()`, `erofs_get_acl()`, `erofs_xattr_fill_inode_fingerprint()`, `erofs_inode_has_noacl()`. `CONFIG_EROFS_FS_XATTR` and `CONFIG_EROFS_FS_POSIX_ACL` determine whether real implementations or null/stub forms are used.
- **Dependencies:** Includes `internal.h`, POSIX ACL xattr definitions, and generic xattr APIs.
- **Integration role:** Centralizes optional xattr/ACL ABI used by mount setup, inode operations, and page-cache-share support without forcing callers to scatter `#ifdef`s.
- **Risks:** The null-macro pattern (`erofs_listxattr`, `erofs_get_acl`) means callers must tolerate function-pointer-like `NULL` forms correctly; misuse would show up as build-time or indirect-call issues.
- **Study notes:** This file is mostly about feature gating and linkage shape rather than behavior.
