# Research: sources/bpf-next/fs/nfs/symlink.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs/symlink.c`
- Purpose: Minimal symlink target caching and `get_link` support for NFS inodes using page cache folio 0.
- Important symbols/configuration: `nfs_symlink_filler` fills a folio via `NFS_PROTO(inode)->readlink`; `nfs_get_link` handles both RCU and non-RCU pathwalk modes and installs `page_put_link` in the delayed-call cleanup; `nfs_symlink_inode_operations` exposes `get_link/getattr/setattr`.
- Dependencies/integration: Depends on mapping revalidation helpers, page-cache helpers (`filemap_get_folio`, `read_cache_folio`), and protocol `readlink` callbacks.
- Risks/study notes: RCU pathwalk is intentionally conservative: any stale or non-uptodate folio returns `-ECHILD` to force a ref-walk retry. The implementation assumes symlink contents fit in the single cached folio path used here.
