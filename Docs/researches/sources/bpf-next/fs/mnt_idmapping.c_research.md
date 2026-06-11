# Research: sources/bpf-next/fs/mnt_idmapping.c

Source group: `group-003605-2190d3fc789b`
Grouped report: `Docs/researches/groups/group-003605-2190d3fc789b_research.md`

## `sources/bpf-next/fs/mnt_idmapping.c`
- Purpose: implementation of mount idmaps used by the VFS to translate inode ownership between filesystem user namespaces and per-mount mappings.
- Important symbols:
  - Global singletons `nop_mnt_idmap` (identity mapping) and `invalid_mnt_idmap` (maps everything to invalid ids).
  - Mapping helpers: `make_vfsuid()`, `make_vfsgid()`, `from_vfsuid()`, `from_vfsgid()`.
  - Lifetime helpers: `alloc_mnt_idmap()`, `mnt_idmap_get()`, `mnt_idmap_put()`.
  - `statmount_mnt_idmap()` serializes mappings for mount reporting.
- Dependencies/integration:
  - Uses `user_namespace` uid/gid maps, `map_id_up/down`, `make_kuid/kgid`, `from_kuid/kgid`, refcounting, and `seq_file`.
  - This is a central dependency for permission/ownership code in `fs/namei.c` and for filesystems that honor `idmap` parameters.
- Risks/edge cases:
  - `copy_mnt_idmap()` rejects a source map with `nr_extents == 0`; the caller must only allocate from fully initialized namespaces.
  - Fast paths rely on pointer identity checks against the two static singleton mappings.
  - Extended maps allocate `forward` and `reverse` arrays separately; partial allocation failure must unwind correctly.
- Study notes:
  - `initial_idmapping()` is just `ns == &init_user_ns`; most helpers optimize identity mappings aggressively.
  - `statmount_mnt_idmap()` emits only mappings resolvable in the caller’s current user namespace.
