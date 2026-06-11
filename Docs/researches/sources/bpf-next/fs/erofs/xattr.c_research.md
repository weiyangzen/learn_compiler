# Research: sources/bpf-next/fs/erofs/xattr.c

Source group: `group-003564-fafe221e8bf8`
Grouped report: `Docs/researches/groups/group-003564-fafe221e8bf8_research.md`

## `sources/bpf-next/fs/erofs/xattr.c`
- **Purpose:** Implements EROFS extended attribute discovery, lookup, listing, prefix-table loading, POSIX ACL access, and inode-share fingerprint extraction.
- **Important symbols/config:** `erofs_init_inode_xattrs()`, `erofs_getxattr()`, `erofs_listxattr()`, `erofs_xattr_iter_inline()/shared()`, `erofs_xattr_prefixes_init()`, `erofs_xattr_handlers`, `erofs_get_acl()`, `erofs_xattr_fill_inode_fingerprint()`. Uses inode flags `EROFS_I_EA_INITED_BIT` / `EROFS_I_BL_XATTR_BIT` for one-time initialization.
- **Dependencies:** Relies on on-disk xattr headers/entries, metabuf reads, prefix metadata loaded from superblock-controlled locations, Linux xattr handler framework, XXH32-based xattr-name filtering, and optional POSIX ACL/security/page-cache-share configs.
- **Integration role:** Provides `sb->s_xattr` handlers wired in `super.c`, initializes per-inode shared xattr ID arrays lazily, and enables higher-level features like ACLs and page-cache sharing through special xattrs.
- **Risks:** Parsing is corruption-sensitive: shared-count bounds, entry size validation, long-prefix index bounds, and metabox/plain source selection all matter. Concurrency relies on bit locks and barriers; incorrect ordering would expose partially initialized xattr state.
- **Study notes:** The lookup path is two-stage: inline xattrs first, then shared xattrs referenced via IDs. The prefix system is important because long prefixes split into `base_index + infix + name`, which affects both list and get matching semantics.
