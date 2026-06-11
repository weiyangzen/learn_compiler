# Research: sources/bpf-next/fs/btrfs/super.c

Source group: `group-003544-3d0d1f0c2ced`
Grouped report: `Docs/researches/groups/group-003544-3d0d1f0c2ced_research.md`

## `sources/bpf-next/fs/btrfs/super.c`
Purpose: Btrfs superblock, mount/remount, option parsing, statfs, freeze/unfreeze, control-device ioctl, and module init/exit implementation.

- Important symbols/configuration:
  `struct btrfs_fs_context` stores parsed mount/reconfigure state: subvolume selectors, compression, thread pool, commit interval, metadata ratio, mount options.
  `btrfs_fs_parameters[]` defines the fs_context parameter table and mount-option ABI, including compatibility aliases like `norecovery` and deprecated `usebackuproot`.
  `btrfs_parse_compress()` and `btrfs_parse_param()` translate option strings into `mount_opt`, compression type/level, and per-mount settings.
  `btrfs_check_options()` validates combinations, especially RO-only rescue options and free-space-tree constraints.
  `btrfs_set_free_space_cache_settings()` derives runtime free-space-cache mode from sectorsize, zoned mode, on-disk state, and explicit options.
  `btrfs_fill_super()`, `btrfs_get_tree_super()`, `btrfs_get_tree_subvol()`, `mount_subvol()` implement new-mount-API mounting, superblock reuse, and subvolume-root selection.
  `btrfs_reconfigure()`, `btrfs_remount_ro()`, `btrfs_remount_rw()` handle remount transitions, including discard, async reclaim work cancellation, cleaner interactions, and thread-pool resizing.
  `btrfs_statfs()` computes `df`-visible capacity using space_info totals, device free-space simulation (`btrfs_calc_avail_data_space()`), and metadata exhaustion heuristics.
  `btrfs_sync_fs()`, `btrfs_freeze()`, `btrfs_unfreeze()` integrate with VFS sync/freeze semantics.
  `btrfs_control_ioctl()` backs `/dev/btrfs-control` admin ioctls.
  `mod_init_seq[]` centralizes subsystem/module initialization ordering and rollback.
- Dependencies visible here:
  extensive ties to core Btrfs subsystems: open/close ctree, transactions, compression, discard, qgroups, scrub, dev-replace, zoned mode, tests, free-space cache, extent-map shrinker, and VFS fs_context/super_operations APIs.
- Integration role:
  this is the top-level integration point between VFS mount/remount/lifecycle hooks and the rest of the Btrfs subsystem.
- Risks:
  mount/remount behavior is intentionally compatibility-heavy; `ro` handling for subvolume mounts is subtle and explained in the long comment near `btrfs_reconfigure_for_mount()`.
  Option parsing has many coupled toggles (`compress` vs `datacow`/`datasum`, `space_cache` vs `free_space_tree`, discard modes); bad changes easily break user-visible mount ABI.
  `btrfs_statfs()` is heuristic, especially around metadata exhaustion and mixed profiles.
  Freeze/unfreeze superblock validation can turn unexpected external device changes into filesystem error state.
- Study notes:
  read in layers: parameter tables, `btrfs_parse_param()`, mount tree setup, remount paths, then `statfs`.
  The long comment about old vs new mount API is essential for understanding why subvolume mounts may trigger internal reconfiguration.
