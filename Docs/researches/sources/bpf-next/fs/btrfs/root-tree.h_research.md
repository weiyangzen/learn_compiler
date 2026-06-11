# Research: sources/bpf-next/fs/btrfs/root-tree.h

Source group: `group-003541-cf91474563f9`
Grouped report: `Docs/researches/groups/group-003541-cf91474563f9_research.md`

## `sources/bpf-next/fs/btrfs/root-tree.h`
- Purpose: declares the root-tree operations exported by `root-tree.c`: metadata reservation for subvolume operations, add/delete root refs, insert/update/delete/find root items, orphan-root discovery, root-node serialization, legacy-root-item initialization, and root timestamp updates.
- Important API surface: relocation code consumes `btrfs_insert_root()` and `btrfs_update_root()` for reloc-root persistence; snapshot/subvolume code uses `btrfs_subvolume_reserve_metadata()`, `btrfs_add_root_ref()`, and `btrfs_del_root_ref()`; mount/recovery paths use `btrfs_find_root()` and `btrfs_find_orphan_roots()`.
- Dependencies/integration: exposes only core types and avoids implementation detail, so it is the stable linkage point between root-tree logic and transaction/snapshot/relocation callers elsewhere in Btrfs.
- Risks: the header is small, but prototypes define mutability and call contracts. In particular, `btrfs_update_root()` takes a non-const `struct btrfs_key *`, matching code that may reuse/update keys during root-item operations.
- Study notes: treat this as the minimal map of root-tree services. Pair it with `root-tree.c` to understand which higher-level subsystems are expected to manipulate root items directly versus through other helpers.
