# Research: sources/bpf-next/fs/pnode.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/pnode.c`
- Purpose: mount propagation engine for shared/slave/private/unbindable mount trees, including propagation-aware clone/attach and propagated unmount selection.
- Important symbols: `change_mnt_propagation()`, `bulk_make_private()`, `propagate_mnt()`, `propagate_umount()`, `propagate_mount_busy()`, `propagation_would_overmount()`, plus traversal helpers like `propagation_next()`, `next_group()`, and `find_master()`.
- Dependencies: relies on `struct mount` topology (`mnt_master`, peer/share lists, slave lists, `overmount`), namespace membership, mountpoint lookup, and helpers from `mount.c`/`internal.h` such as `copy_tree()`, `count_mounts()`, `__lookup_mnt()`, `move_from_ns()`.
- Integration role: this file is the propagation policy layer used when mount attributes change, mounts are replicated across peer groups, or an unmount must expand to propagated copies.
- Risks: the algorithms mutate linked peer/slave graphs in place; incorrect marking or traversal can leak group IDs, break propagation graphs, or over/under-unmount. Locking assumptions are explicit and critical (`namespace_sem`, `mount_lock`, stable mountpoints).
- Study notes: read `propagate_mnt()` and `propagate_umount()` as graph algorithms. The comments around “non-shifting”, “non-revealing”, and overmount reparenting are key to understanding why candidate trimming is multi-phase.
