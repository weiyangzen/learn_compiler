# Research: sources/bpf-next/fs/cachefiles/xattr.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/xattr.c`
- **Purpose:** Stores and verifies cache coherency metadata for objects and volumes using xattrs.
- **Important symbols:** on-disk structs `cachefiles_xattr`, `cachefiles_vol_xattr`; `cachefiles_set_object_xattr()`, `cachefiles_check_auxdata()`, `cachefiles_remove_object_xattr()`, `cachefiles_prepare_to_write()`, `cachefiles_set_volume_xattr()`, `cachefiles_check_volume_xattr()`.
- **Dependencies:** VFS xattr APIs, FS-Cache cookie aux/coherency data, mount write helpers, error injection.
- **Integration role:** Primary coherency mechanism. Object xattrs encode object size, content state, and aux data; volume xattrs encode volume coherency data. Lookup/open paths validate these before reusing existing cache content.
- **Risks:** A mismatch returns `-ESTALE`, forcing replacement. Dirty-content handling is only warned as `TODO: Begin conflict resolution`, so recovery semantics for `CACHEFILES_CONTENT_DIRTY` are intentionally incomplete here.
- **Study notes:** Read alongside `interface.c` and `namei.c` to see when xattrs are set, checked, removed, and used to decide staleness.
