# Research: sources/bpf-next/fs/ceph/acl.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/ceph/acl.c`
- **Purpose:** POSIX ACL get/set and ACL initialization logic for CephFS.
- **Important symbols:** `ceph_set_cached_acl()`, `ceph_get_acl()`, `ceph_set_acl()`, `ceph_pre_init_acls()`, `ceph_init_inode_acls()`.
- **Dependencies:** Ceph xattr/setattr helpers (`__ceph_getxattr`, `__ceph_setxattr`, `__ceph_setattr`), POSIX ACL conversion helpers, Ceph inode caps/locking, pagelist encoding for create-time ACL payloads.
- **Integration role:** Bridges Ceph metadata operations with Linux VFS ACL caching. It caches ACLs only when `CEPH_CAP_XATTR_SHARED` is issued, serializes ACL xattrs for create requests, and updates inode mode when access ACL semantics require it.
- **Risks:** `ceph_get_acl()` retries `-ERANGE` up to 10 times due to dynamic xattr sizing. `ceph_set_acl()` may modify mode before setting xattr and attempts rollback on xattr failure. Snapshot inodes reject ACL changes with `-EROFS`.
- **Study notes:** Pay attention to the distinction between runtime ACL fetch/set and create-time pre-initialization via `ceph_pre_init_acls()`, which packages both access and default ACLs into a Ceph pagelist.
