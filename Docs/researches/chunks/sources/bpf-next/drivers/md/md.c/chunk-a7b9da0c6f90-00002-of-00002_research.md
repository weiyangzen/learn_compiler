## `sources/bpf-next/drivers/md/md.c`

This chunk covers MD RAID core recovery orchestration, spare-device removal/addition, sync-thread lifecycle, bad-block updates, clustered metadata reload handling, boot-time autodetection, and module init/exit plumbing.

**Purpose**
- Coordinates when an MD array should update metadata, remove faulty devices, add spares, start reshape/resync/recovery, or reap a completed sync thread.
- Bridges array state flags, personality callbacks, sysfs notifications, workqueues, and superblock updates.
- Provides bad-block recording helpers and clustered RAID superblock reload/change propagation.
- Registers the MD block-device majors, proc/sysctl/module parameters, reboot notifier, and cleanup paths.

**Important Symbols And Configuration**
- Recovery decision/control:
  - `md_check_recovery(struct mddev *mddev)`
  - `md_should_do_recovery()`
  - `md_choose_sync_action()`
  - `md_start_sync()`
  - `md_reap_sync_thread()`
  - `unregister_sync_thread()`
- Spare handling:
  - `md_spares_need_change()`
  - `remove_spares()`
  - `remove_and_add_spares()`
  - visible partial helper ending in addability logic, using flags such as `Faulty`, `Journal`, `Bitmap_sync`.
- Bad-block helpers:
  - `rdev_set_badblocks()`
  - `rdev_clear_badblocks()`
- Reshape/blocked helpers:
  - `md_finish_reshape()`
  - `md_wait_for_blocked_rdev()`
- Clustered metadata handling:
  - `check_sb_changes()`
  - `read_rdev()`
  - `md_reload_sb()`
- Init/exit/autodetect:
  - `md_init()`
  - `md_exit()`
  - `md_geninit()`
  - `md_notify_reboot()`
  - `md_autodetect_dev()`
  - `md_autostart_arrays()`
- Module parameters:
  - `start_ro`
  - `start_dirty_degraded`
  - `new_array`
  - `create_on_open`
  - `legacy_async_del_gendisk`
  - `check_new_feature`
- Key recovery bits:
  - `MD_RECOVERY_NEEDED`
  - `MD_RECOVERY_RUNNING`
  - `MD_RECOVERY_DONE`
  - `MD_RECOVERY_SYNC`
  - `MD_RECOVERY_RESHAPE`
  - `MD_RECOVERY_RECOVER`
  - `MD_RECOVERY_LAZY_RECOVER`
  - `MD_RECOVERY_CHECK`
  - `MD_RECOVERY_REQUESTED`
  - `MD_RECOVERY_INTR`
  - `MD_RECOVERY_FROZEN`
- Key superblock/change bits:
  - `MD_SB_CHANGE_DEVS`
  - `MD_SB_CHANGE_PENDING`
  - `MD_SB_CHANGE_CLEAN`
  - clustered/metadata features such as `MD_FEATURE_RESHAPE_ACTIVE` and `MD_FEATURE_RECOVERY_OFFSET`.

**Dependencies**
- Uses MD core data structures: `struct mddev`, `struct md_rdev`, `mdp_super_t`, `struct mdp_superblock_1`.
- Depends heavily on RAID personality callbacks through `mddev->pers`, including:
  - `hot_remove_disk`
  - `hot_add_disk`
  - `check_reshape`
  - `sync_request`
  - `spare_active`
  - `resize`
  - `start_reshape`
  - `finish_reshape`
  - `update_reshape_pos`
- Uses bitmap support through `md_bitmap_enabled()` and `mddev->bitmap_ops`.
- Uses kernel synchronization and infrastructure:
  - RCU iteration
  - spinlocks
  - mutexes
  - workqueues
  - wait queues
  - sysfs notifications
  - procfs/sysctl registration
  - reboot notifiers
  - block-device major registration
- Cluster integration depends on `mddev->cluster_ops`, including `resync_finish()`, `update_size()`, `resync_status_get()`.

**Integration Role**
- `md_check_recovery()` is the central periodic maintenance entry point for per-array MD threads. It decides whether recovery-related work is needed, updates superblocks, handles safemode transitions, reaps completed sync threads, and queues `md_start_sync()` on `md_misc_wq`.
- `md_start_sync()` runs asynchronously and chooses whether to reshape, resync, recover, or just remove/add devices. If a real sync operation is needed, it registers an MD sync thread using `md_register_thread(md_do_sync, ...)`.
- `md_reap_sync_thread()` finalizes completed recovery/reshape, activates spares through the personality, updates metadata, clears recovery flags, notifies sysfs, and wakes waiters.
- Clustered paths reload superblocks from peer-visible metadata and reconcile device roles, array size, reshape state, and recovery offsets.
- Init/exit code wires the MD subsystem into kernel boot/module lifecycle and exposes runtime controls through module parameters and `/proc/mdstat`.

**Risks And Edge Cases**
- Recovery state is flag-driven and order-sensitive. Several comments explicitly guard against transient or repeated `MD_RECOVERY_NEEDED` behavior.
- `md_start_sync()` suspends/resumes arrays around spare changes; it deliberately uses `__mddev_resume(mddev, false)` to avoid retriggering recovery work.
- Failed or addable spare handling depends on personality callbacks accepting or rejecting devices; failures are often tolerated but require metadata/sysfs consistency.
- Read-only arrays follow a special path: they may remove failed devices and add already-synced devices but avoid broader recovery work.
- Bad-block recording failure marks the rdev faulty via `md_error()` to avoid later reads from sectors that could not be tracked.
- `rdev_set_badblocks()` avoids recording bad blocks for already faulty devices to reduce superblock-update/deadlock risk with external management.
- Clustered role changes are delicate: remote activation, candidate removal, faulty marking, reshape-position propagation, and recovery-offset handling all occur from superblock state.
- `md_reload_sb()` searches rdevs under RCU-style iteration but then reloads metadata and calls mutation-heavy helpers; correct external locking expectations are not visible in this chunk.
- `md_exit()` waits for poll/select waiters before removing proc entries and destroys the workqueue only after exporting arrays and dropping references.

**Study Notes**
- Track the lifecycle around `MD_RECOVERY_RUNNING`: it is set before queueing sync work, prevents concurrent sync startup, and is cleared either by the no-work path or by `md_reap_sync_thread()`.
- Distinguish recovery modes:
  - reshape uses `reshape_position != MaxSector`
  - resync uses `resync_offset < MaxSector`
  - recovery is chosen after spare removal/addition or lazy recovery
- `remove_and_add_spares()` is both cleanup and admission control: it removes failed/removable rdevs, resets recovery offsets for normal spares, calls personality `hot_add_disk()`, links sysfs, and marks device metadata changed.
- Superblock flags are the bridge between in-memory state and persistent array metadata; many paths set `MD_SB_CHANGE_DEVS`, `MD_SB_CHANGE_CLEAN`, or `MD_SB_CHANGE_PENDING` rather than writing directly.
- The clustered code should be read with the superblock layout nearby, especially `dev_roles`, `feature_map`, `events`, `raid_disks`, `size`, and `reshape_position`.
- The chunk begins mid-function, so the complete addability predicate is only partially visible; avoid relying on its full preconditions without reading the earlier part of the file.
