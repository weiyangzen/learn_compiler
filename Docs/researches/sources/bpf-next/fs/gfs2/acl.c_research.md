# Research: sources/bpf-next/fs/gfs2/acl.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/acl.c`
- Purpose: reads and writes POSIX ACLs stored as GFS2 xattrs, with glock and quota coordination.
- Important symbols/config: `gfs2_get_acl`, `__gfs2_get_acl`, `gfs2_set_acl`, `__gfs2_set_acl`, `gfs2_acl_name`; `GFS2_ACL_MAX_ENTRIES` is enforced by callers through the header macro.
- Dependencies/integration: uses `gfs2_xattr_acl_get`/`__gfs2_xattr_set`, VFS POSIX ACL helpers (`posix_acl_from_xattr`, `posix_acl_update_mode`, `set_cached_acl`), and GFS2 glock/quota helpers.
- Risks: lock mode differs for read vs write; calling in RCU mode is unsupported (`-ECHILD`). Mode updates for access ACLs are coupled to ACL writes and must stay atomic with inode dirtying.
- Study notes: ACL storage is entirely xattr-backed here; `ip->i_eattr` is the fast visible gate for “no ACL/eattr area”.
