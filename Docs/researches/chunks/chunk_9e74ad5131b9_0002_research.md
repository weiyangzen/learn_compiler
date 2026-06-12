# Chunk Research: chunk_9e74ad5131b9_0002

Source path: `sources/linux/drivers/md/md.c`
Line range: 10022-11011

## Scope

This chunk covers the end of md's recovery and spare-device orchestration, bad-block helpers exported to RAID personalities, reboot/module lifecycle plumbing, clustered-superblock reload handling, non-module boot-time autodetection, module unload, module parameters, and module metadata.

The range begins in the middle of `rdev_addable()`; the initial checks for `rdev->mddev`, `Candidate`, `raid_disk`, and `Faulty` are immediately before this chunk. It ends at module aliases for the MD block-device major.

## APIs And Data Defined

- `md_spares_need_change(struct mddev *mddev)` scans `mddev->disks` under RCU and reports whether any rdev is removable or addable.
- `remove_spares(struct mddev *mddev, struct md_rdev *this)` invokes the personality `hot_remove_disk()` callback for removable rdevs, unlinks removed rdevs from sysfs, records `saved_raid_disk`, sets `raid_disk = -1`, notifies degraded state, and returns a removal count.
- `remove_and_add_spares(struct mddev *mddev, struct md_rdev *this)` combines failed/spare removal with `hot_add_disk()` for addable rdevs, links successful additions in sysfs, emits md events, and marks `MD_SB_CHANGE_DEVS`.
- `md_choose_sync_action(struct mddev *mddev, int *spares)` decides whether the next sync worker should reshape, resume resync, recover using spares, or do nothing.
- `md_start_sync(struct work_struct *ws)` is the queued work function in `mddev->sync_work`; it locks the array, chooses an action, optionally writes bitmap pages, registers an `md_do_sync` thread, resumes suspended I/O, and wakes/announces the sync action.
- `unregister_sync_thread(struct mddev *mddev)` reaps a completed sync thread only when `MD_RECOVERY_DONE` is set.
- `md_should_do_recovery(struct mddev *mddev)` is a predicate for the main md thread: recovery is needed for recovery flags, superblock changes, safemode clean transitions, or immediate safemode completion.
- `md_check_recovery(struct mddev *mddev)` is exported and is the main generic md maintenance loop. It runs bitmap daemon work, handles pending signals by entering immediate safemode, updates superblocks, reaps completed sync threads, clears/sets recovery flags, and queues `mddev->sync_work`.
- `md_reap_sync_thread(struct mddev *mddev)` is exported and finalizes a completed sync/reshape/recovery: unregisters the sync thread, activates spares through `pers->spare_active()`, updates metadata, calls cluster finish/update hooks, clears recovery action flags, emits sysfs/event notifications, and wakes waiters.
- `md_wait_for_blocked_rdev(struct md_rdev *rdev, struct mddev *mddev)` is exported; it notifies rdev state, waits up to five seconds for `rdev_blocked()` to clear, then drops a pending reference.
- `md_finish_reshape(struct mddev *mddev)` is exported; personalities call it after reshape to move every rdev from `new_data_offset` to `data_offset` and adjust usable sectors.
- `rdev_set_badblocks()` and `rdev_clear_badblocks()` are GPL-exported rdev bad-block APIs. They translate logical sectors by either `data_offset` or `new_data_offset`, update `rdev->badblocks`, notify sysfs state/badblock files, and in the set path mark md metadata dirty and wake the md thread.
- `md_notify_reboot()` and `md_notifier` register a high-priority reboot notifier that stops writes and forces safemode for persistent arrays.
- `md_geninit()` creates `/proc/mdstat`.
- `md_init()` is the `subsys_initcall` entry point. It initializes bitmap backends, creates `md_misc_wq`, registers `md` and `mdp` block majors, registers reboot/sysctl hooks, and creates proc state.
- `check_sb_changes()`, `read_rdev()`, and exported `md_reload_sb()` implement clustered metadata reload and reconciliation from another node's superblock.
- Under `#ifndef MODULE`, `detected_devices_mutex`, `all_detected_devices`, `struct detected_devices_node`, `md_autodetect_dev()`, and `md_autostart_arrays()` implement boot-time autodetection and autorun for detected RAID components.
- `md_exit()` is the module exit path: unregisters block majors, reboot/sysctl hooks, wakes mdstat waiters, removes proc state, exports arrays, drops mddev refs, destroys `md_misc_wq`, and exits bitmap support.
- `get_ro()`/`set_ro()` back the `start_ro` module parameter. Additional parameters exposed here are `start_dirty_degraded`, `new_array`, `create_on_open`, `legacy_async_del_gendisk`, and `check_new_feature`.

## Control Flow

Recovery flow is split between the md array thread and workqueue/sync-thread contexts. `md_check_recovery()` is the array-thread entry: it first lets bitmap code do periodic work, converts signals into immediate safemode when appropriate, and returns early unless `md_should_do_recovery()` finds work. If it can take `reconfig_mutex`, it handles read-only arrays specially by reaping or queuing only spare add/remove work. For writable arrays, it handles clustered removals, safemode `set_in_sync()`, metadata writes via `md_update_sb()`, reaps a running completed sync, then sets `MD_RECOVERY_RUNNING` and queues `md_start_sync()` when `MD_RECOVERY_NEEDED` was present and recovery is not frozen.

`md_start_sync()` runs later on `md_misc_wq`. If spare layout may change outside reshape, it suspends the mddev, locks it, and either performs read-only spare cleanup/addition or calls `md_choose_sync_action()`. That decision prefers active reshape, then resumed resync, then add/remove spares and recovery, then delayed user-requested sync/check. When a sync action is valid and the personality has `sync_request`, it registers `md_do_sync` as `mddev->sync_thread`, wakes it, notifies `sync_action`, and emits an md event. Failure paths clear recovery action bits, wake `resync_wait`, optionally notify sysfs, and resume without re-setting `MD_RECOVERY_NEEDED`.

Sync completion flows back through `MD_RECOVERY_DONE`: `md_check_recovery()` calls `unregister_sync_thread()`, which calls `md_reap_sync_thread()` only when completion is visible. `md_reap_sync_thread()` unregisters the thread, optionally activates spares, persists metadata, calls cluster finish/update hooks, clears recovery flags, then sets `MD_RECOVERY_NEEDED` again for a follow-up pass.

Clustered metadata flow starts at exported `md_reload_sb(mddev, nr)`. It locates the rdev by descriptor number, reloads that device's superblock through `read_rdev()`, applies global/device changes through `check_sb_changes()`, then reloads all non-faulty rdevs to refresh their `recovery_offset`. `check_sb_changes()` can resize the array, kick failed candidates, activate spares, mark devices faulty/journal, update `raid_disks`, and start/finish local tracking of a remote reshape.

Initialization and teardown are conventional kernel module flows: `md_init()` unwinds partial init in reverse order on error; `md_exit()` unregisters externally visible hooks first, wakes poll/select waiters, removes `/proc/mdstat`, exports arrays, and tears down the workqueue/bitmap support.

## State And Data Effects

- `mddev->recovery` is the main state machine in this chunk. Bits set/cleared include `MD_RECOVERY_NEEDED`, `RUNNING`, `DONE`, `INTR`, `SYNC`, `RECOVER`, `LAZY_RECOVER`, `RESHAPE`, `REQUESTED`, `CHECK`, `FROZEN`, and `MD_RESYNCING_REMOTE`.
- `mddev->sb_flags` is used to request superblock persistence, especially `MD_SB_CHANGE_DEVS`, `MD_SB_CHANGE_PENDING`, and clean-state changes after bad-block updates.
- Rdev state changes include `raid_disk`, `saved_raid_disk`, `recovery_offset`, `data_offset`, `new_data_offset`, `sectors`, `sb_page`, `sb_loaded`, and flags such as `Faulty`, `Journal`, `Candidate`, `ClusterRemove`, `Blocked`, `In_sync`, `AutoDetected`, `ExternalBbl`, and `Bitmap_sync`.
- Sysfs/proc/user-visible state is updated through `sysfs_link_rdev()`, `sysfs_unlink_rdev()`, `sysfs_notify_dirent_safe()` for degraded/action/completed/rdev badblock state, `/proc/mdstat`, md events, and module parameters.
- Global lifecycle state includes `md_misc_wq`, `mdp_major`, `raid_table_header`, `md_notifier`, `all_mddevs`, `md_unloading`, `all_detected_devices`, and `pending_raid_disks`.
- Locking visible in the chunk uses RCU for rdev scans, `reconfig_mutex` via mddev lock helpers, `all_mddevs_lock` for the global mddev list, `detected_devices_mutex` for boot autodetect nodes, spinlocking around `set_in_sync()`, and wait queues `resync_wait`, `mddev->sb_wait`, rdev `blocked_wait`, and `md_event_waiters`.

## Dependencies

- Personality callbacks from `struct md_personality` drive array-specific behavior: `hot_add_disk`, `hot_remove_disk`, `check_reshape`, `sync_request`, `spare_active`, `resize`, `update_reshape_pos`, `start_reshape`, and `finish_reshape`.
- Bitmap operations are reached through `md_bitmap_enabled()` and `mddev->bitmap_ops`, especially `daemon_work`, `write_all`, and `update_sb`.
- Cluster behavior depends on `mddev_is_clustered()` and `struct md_cluster_operations` callbacks such as `resync_finish`, `update_size`, and `resync_status_get`.
- Metadata parsing depends on `super_types[mddev->major_version].load_super()`, `alloc_disk_sb()`, `struct mdp_superblock_1`, feature bits like `MD_FEATURE_RECOVERY_OFFSET` and `MD_FEATURE_RESHAPE_ACTIVE`, and uapi role constants such as `MD_DISK_ROLE_FAULTY`, `MD_DISK_ROLE_JOURNAL`, and `MD_DISK_ROLE_SPARE`.
- Kernel infrastructure dependencies include workqueues, kthreads via `md_register_thread()`/`md_unregister_thread()`, notifier blocks, sysctl registration, blkdev major registration, procfs creation/removal, module parameters, RCU lists, wait queues, and kernel memory allocation.
- Boot autodetect depends on earlier `md_import_device()`, `pending_raid_disks`, and `autorun_devices()`, which are outside this chunk.

## Risks And Invariants

- `MD_RECOVERY_RUNNING` is used as both "sync thread running" and "sync work about to start" state. Ordering matters: `md_check_recovery()` sets it before clearing `MD_RECOVERY_NEEDED` to avoid transient sysfs `sync_action` confusion.
- `md_start_sync()` deliberately resumes with `__mddev_resume(mddev, false)` after work triggered by `MD_RECOVERY_NEEDED`; changing this to a resume path that re-flags recovery can retrigger the loop described in the nearby bug comment.
- Spares must not be removed while a sync thread is active when operating on a specific rdev. `remove_and_add_spares()` has an early guard for this.
- Read-only arrays may remove failed devices and re-add already-in-sync devices, but must not start general sync work. `md_start_sync()` and `md_check_recovery()` both have read-only branches that preserve this policy.
- `remove_spares()` depends on `pers->hot_remove_disk()` returning zero for success; `remove_and_add_spares()` depends on `pers->hot_add_disk()` returning zero for success. Misinterpreting these callback conventions would invert hotplug behavior.
- `read_rdev()` temporarily swaps `rdev->sb_page`; on load failure it must restore the old page and `sb_loaded` state, while on success it releases the old page. This path is sensitive to page lifetime and superblock reload errors.
- Clustered role reconciliation can kick devices, activate spares, mark devices faulty, resize arrays, and start/finish reshape based on remote metadata. It assumes the loaded superblock role table matches local `desc_nr` values.
- `rdev_set_badblocks()` treats badblock-set failure as serious enough to call `md_error()`. It also ignores new badblocks on already faulty rdevs to avoid metadata-update deadlocks with external management.
- `md_notify_reboot()` uses `mddev_trylock()` under a global-list iteration pattern that drops and reacquires `all_mddevs_lock`; reference handling through `mddev_get()` and `mddev_put_locked()` is the invariant that keeps entries alive across the unlocked section.
- `md_exit()` destroys `md_misc_wq` after exporting arrays because mddev destruction may be scheduled on that workqueue. Reordering teardown around array export, workqueue destruction, or mddev refs can strand cleanup work.
- Init error unwind calls `md_llbitmap_exit()` after a successful `md_llbitmap_init()`, while the visible module-exit path only calls `md_bitmap_exit()`. Whether llbitmap teardown is nested under `md_bitmap_exit()` or missing is a cross-chunk/file lifecycle point to verify.

## Unresolved Cross-Chunk References

- The beginning of `rdev_addable()` and all of `rdev_removeable()`/`rdev_is_spare()` are before line 10022; this chunk only sees the latter part of the addable policy.
- Core helpers called here but defined earlier in `md.c` include `mddev_suspend()`, `__mddev_resume()`, `md_update_sb()`, `set_in_sync()`, `update_raid_disks()`, `export_array()`, `__md_stop_writes()`, `md_import_device()`, `autorun_devices()`, and `add_named_array()`.
- Sync engine internals are outside this chunk: `md_do_sync()`, `md_done_sync()`, `md_sync_error()`, sync min/max handling, and how personalities implement `sync_request`.
- Personality implementations live in other files such as `raid1.c`, `raid10.c`, `raid5.c`, `raid0.c`, and `md-linear.c`; callback side effects cannot be fully resolved from this chunk.
- Bitmap implementations are outside this chunk (`md-bitmap.c`, `md-llbitmap.c`, and related headers), so the exact persistence and daemon-work behavior behind `bitmap_ops` is external.
- Cluster operations are implemented in `md-cluster.c`; this chunk only shows call sites for metadata reload, remote reshape, resync finish, and size update.
- Module init relies on definitions of `md_bitmap_init()`, `md_llbitmap_init()`, `md_probe()`, `raid_table`, and block-device probing paths outside this range.
- The non-module boot autodetection block is compiled out for module builds; its call sites, especially partition scanning that calls `md_autodetect_dev()`, are outside this chunk.
