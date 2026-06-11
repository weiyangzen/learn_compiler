# Research: sources/bpf-next/fs/fuse/acl.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fuse/acl.c`
- **Purpose:** FUSE POSIX ACL get/set support via xattr round-trips to the userspace daemon.
- **Important symbols:** `__fuse_get_acl` fetches ACL xattrs and decodes them with `posix_acl_from_xattr`; `fuse_no_acl` blocks ACL handling for older daemons in non-init user namespaces; `fuse_get_acl` and `fuse_get_inode_acl` serve VFS ACL lookups; `fuse_set_acl` encodes ACLs with `posix_acl_to_xattr` and sends them through `fuse_setxattr`/`fuse_removexattr`.
- **Dependencies/config:** Depends on `fuse_getxattr`, `fuse_setxattr`, `fuse_removexattr`, ACL xattr helpers, namespace-aware ACL conversion, and inode attr invalidation helpers.
- **Integration role:** Bridges VFS ACL APIs to daemon-supported xattrs while preserving backwards compatibility for old FUSE servers.
- **Risks:** Semantics intentionally vary based on `fc->posix_acl`; some older daemons may store ACL xattrs without VFS permission enforcement. Size is capped at `PAGE_SIZE`.
- **Study notes:** The compatibility split between “ACLs exist as xattrs” and “kernel enforces POSIX ACL behavior” is the core nuance here.
