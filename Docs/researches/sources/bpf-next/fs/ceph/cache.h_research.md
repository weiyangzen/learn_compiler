# Research: sources/bpf-next/fs/ceph/cache.h

Source group: `group-003552-1ad1ace92d91`
Grouped report: `Docs/researches/groups/group-003552-1ad1ace92d91_research.md`

## `sources/bpf-next/fs/ceph/cache.h`
Compile-time fscache abstraction for Ceph.

- Purpose: declare the fscache wrapper API and provide `CONFIG_CEPH_FSCACHE` / no-fscache variants.
- Important symbols:
  - Cookie access and lifecycle: `ceph_fscache_cookie`, `ceph_fscache_register_fs`, `ceph_fscache_register_inode_cookie`, `ceph_fscache_unregister_*`.
  - Data-path helpers: `ceph_fscache_resize`, `ceph_fscache_unpin_writeback`, `ceph_fscache_dirty_folio`, `ceph_is_cache_enabled`.
- Dependencies visible here: `linux/netfs.h`, optional `linux/fscache.h`, `netfs_i_cookie`, `netfs_unpin_writeback`.
- Integration role: lets the rest of Ceph code call a stable API regardless of whether fscache support is compiled in. In the disabled case, dirtying falls back from `netfs_dirty_folio` to `filemap_dirty_folio`.
- Risks / tricky points:
  - Behavior differs materially by config: cache-enabled builds pin/unpin writeback and report cache-enabled state from the cookie; disabled builds become no-ops.
  - `ceph_fscache_resize()` wraps `use_cookie`/`unuse_cookie`; callers rely on this for correct metadata update sequencing.
- Study notes: good file to read before `addr.c` because it clarifies which helpers are real operations and which collapse to no-ops when caching is disabled.
