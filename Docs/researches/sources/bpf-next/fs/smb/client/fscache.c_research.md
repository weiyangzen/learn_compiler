# Research: sources/bpf-next/fs/smb/client/fscache.c

Source group: `group-003661-5d321b492582`
Grouped report: `Docs/researches/groups/group-003661-5d321b492582_research.md`

## `sources/bpf-next/fs/smb/client/fscache.c`
Purpose: CIFS integration with Linux FS-Cache. It creates per-share volume cookies and per-inode cache cookies, populates cache coherency data, and relinquishes/unuses cookies as mount/inode lifecycle changes.

Important symbols and configuration:
- `struct cifs_fscache_inode_key`: cache key material for inode cookies; comment notes it must match inode-lookup comparisons elsewhere.
- `cifs_fscache_fill_volume_coherency()`: encodes volume identity/coherency from `tcon` resource ID, create time, and serial number.
- `cifs_fscache_get_super_cookie()`: acquires a share-level fscache volume keyed by server address and sanitized sharename. Guards one-time acquisition with `tcon->fscache_lock` and `fscache_acquired`.
- `cifs_fscache_release_super_cookie()`: relinquishes volume cookie with current coherency metadata.
- `cifs_fscache_get_inode_cookie()`: builds inode key/coherency from CIFS inode uniqueid, create time, type, ctime/mtime, then acquires the netfs cache cookie and marks the mapping release-always.
- `cifs_fscache_unuse_inode_cookie()` and `cifs_fscache_release_inode_cookie()`: tell fscache when an inode cookie is no longer in active use versus permanently relinquished.

Dependencies:
- Uses the FS-Cache and netfs APIs directly (`fscache_acquire_volume`, `fscache_acquire_cookie`, `fscache_unuse_cookie`, `fscache_relinquish_cookie`).
- Depends on CIFS share/session state (`tcon`, `server->dstaddr`, `tree_name`, volume identifiers) and inode metadata from `struct cifsInodeInfo`.

Integration role:
- This file underpins cache enablement checked in `file.c` through `cifs_fscache_enabled()`, `cifs_invalidate_cache()`, and cookie use/unuse around open/close and I/O.
- Volume cookie identity ties caching to a specific server/share endpoint; inode cookie identity ties cached file data to server file identity plus coherency timestamps.

Risks:
- Cache key construction is correctness-critical. Share-name normalization and inode key fields must remain stable across lookup/acquire sites or stale/colliding cache entries become possible.
- `cifs_fscache_get_super_cookie()` treats `-EBUSY` as key collision and disables caching for that volume; this is safe but can silently reduce caching effectiveness.
- Coherency is timestamp-based for inodes; incorrect timestamp maintenance elsewhere would undermine cache invalidation.

Study notes:
- Read this together with `fscache.h` inline helpers, since most call sites only see the header wrappers.
- The separation between “unuse” and “release” matters: the former updates coherency/size while keeping the cookie alive; the latter destroys association.
