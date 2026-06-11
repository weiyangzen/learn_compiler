# Research: sources/bpf-next/drivers/md/md.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/md/md.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/md/md.c/chunk-a7b9da0c6f90-00001-of-00002_research.md` |
| 2 | 262144-289452 | `Docs/researches/chunks/sources/bpf-next/drivers/md/md.c/chunk-a7b9da0c6f90-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a7b9da0c6f90-00001-of-00002`

## `sources/bpf-next/drivers/md/md.c`

**Purpose**

This chunk is the core Linux MD multiple-device RAID driver implementation. It manages MD array lifecycle, member devices, metadata superblocks, sysfs/proc/ioctl control surfaces, request submission, suspend/resume, bitmap integration, recovery/resync/reshape orchestration, and block-layer registration for `/dev/md*`.

The visible code covers most of the central control plane for MD arrays, including array creation, start/stop, device add/remove, metadata update, sysfs attributes, `/proc/mdstat`, ioctl ABI handling, and sync thread scheduling.

**Important Symbols And Configuration**

Key globals and configuration:

- `md_submodule`: xarray registry for MD personalities, bitmap implementations, and cluster ops.
- `md_misc_wq`: shared workqueue for sync registration, delayed deletion, and dm-raid event work.
- `sysctl_speed_limit_min`, `sysctl_speed_limit_max`, `sysctl_sync_io_depth`: global sync throttling knobs exposed via `/proc/sys/dev/raid/`.
- `create_on_open`, `legacy_async_del_gendisk`, `check_new_feature`: module behavior switches.
- `all_mddevs`: global list of active MD devices protected by `all_mddevs_lock`.
- `super_types[]`: metadata format dispatch table for v0.90 and v1.x superblocks.
- `md_fops`: block device operations for MD disks.
- `md_default_attrs`, `md_redundancy_attrs`, `rdev_default_attrs`: sysfs control surfaces for arrays and member devices.

Major exported APIs visible here include:

- Array lifecycle: `mddev_init`, `mddev_destroy`, `md_alloc`, `md_run`, `do_md_run`, `md_start`, `md_stop`, `md_stop_writes`.
- I/O path: `md_submit_bio`, `md_handle_request`, `md_flush_request`, `md_account_bio`, `md_submit_discard_bio`.
- Suspend/write coordination: `mddev_suspend`, `mddev_resume`, `md_write_start`, `md_write_inc`, `md_write_end`, `md_allow_write`.
- Metadata: `md_write_metadata`, `md_super_wait`, `sync_page_io`, `md_update_sb`.
- Device management: `md_rdev_init`, `md_add_new_disk`, `md_find_rdev_rcu`, `md_find_rdev_nr_rcu`.
- Recovery: `md_sync_action`, `md_do_sync`, `md_done_sync`, `md_sync_error`.
- Submodule registration: `register_md_submodule`, `unregister_md_submodule`.

**Dependencies**

This file is deeply tied to Linux kernel block, sysfs, kobject, procfs, module, RCU, workqueue, kthread, percpu-ref, bio, badblocks, and RAID metadata APIs.

Visible local dependencies:

- `"md.h"`: core MD structures, flags, helpers, personalities, thread declarations.
- `"md-bitmap.h"`: bitmap operations and bitmap stats.
- `"md-cluster.h"`: clustered MD coordination.

Important external kernel interfaces:

- Block layer: `struct gendisk`, `bio`, `submit_bio`, `blk_alloc_disk`, `add_disk`, `del_gendisk`, queue limits, integrity stacking.
- Sysfs/kobject: `kobject_add`, `sysfs_create_group`, `sysfs_notify_dirent_safe`.
- Procfs/seq_file: `/proc/mdstat` implementation.
- ioctl ABI: `mdu_array_info_t`, `mdu_disk_info_t`, `GET_ARRAY_INFO`, `RUN_ARRAY`, `STOP_ARRAY`, etc.
- Synchronization: mutexes, spinlocks, wait queues, RCU, percpu refs.
- Module loading/refcounts: `request_module`, `try_module_get`, `module_put`.

**Integration Role**

This file is the central coordinator between:

- User space tools such as `mdadm` via sysfs, procfs, and ioctls.
- RAID personalities such as RAID0/1/5/6/10 via `struct md_personality`.
- Bitmap implementations via `mddev->bitmap_ops`.
- Clustered MD via `mddev->cluster_ops`.
- The kernel block layer via `md_fops`, request submission, queue limits, and disk registration.
- Underlying component block devices via `struct md_rdev`.

The personalities implement level-specific layout and I/O behavior, while this file owns generic orchestration: metadata validation, event counters, clean/dirty transitions, device binding, recovery scheduling, and exported management ABI.

**Notable Implementation Areas**

Metadata support:

- v0.90 metadata is handled by `super_90_load`, `super_90_validate`, `super_90_sync`, `super_90_rdev_size_change`, and `super_90_allow_new_offset`.
- v1.x metadata is handled by `super_1_load`, `super_1_validate`, `super_1_sync`, `super_1_rdev_size_change`, and `super_1_allow_new_offset`.
- Checksums are explicitly computed with `calc_sb_csum` and `calc_sb_1_csum`.
- v1.x feature flags include reshape, bitmap offset, bad blocks, journal, PPL, multiple PPLs, clustered, replacement, recovery offset, and configurable logical block size.

Sysfs control:

- Array attributes expose level, metadata, bitmap type, layout, raid disks, chunk size, component size, array state, reshape state, consistency policy, serialization policy, logical block size, and more.
- Redundancy attributes expose sync action, speed limits, mismatch count, progress, degraded state, and suspend ranges.
- Member-device attributes expose state, slot, offset, size, bad blocks, recovery start, PPL sector/size, and corrected read errors.

Recovery and sync:

- `md_sync_action()` derives the current action from recovery flags and active array state.
- `action_store()` maps sysfs writes such as `resync`, `recover`, `check`, `repair`, `reshape`, `idle`, and `frozen` into recovery flags.
- `md_do_sync()` performs throttled sync/recovery/reshape loops, coordinates with other arrays sharing physical units, updates `/proc/mdstat` progress, respects min/max sync ranges, and finalizes metadata state.

I/O safety:

- `md_handle_request()` blocks or rejects I/O during suspend windows and uses `active_io` percpu refs to coordinate quiescing.
- `md_write_start()` transitions clean arrays to dirty before writes and waits for metadata updates when needed.
- `mddev_suspend()` kills the active I/O ref and waits for all in-flight requests before reconfiguration.

**Risks And Edge Cases**

- Lock ordering is critical. Comments explicitly warn not to flush `md_misc_wq` while holding `reconfig_mutex`, and several sysfs removals are delayed to avoid deadlocks.
- Metadata writes can retry on `MD_SB_NEED_REWRITE`; failure handling may mark devices faulty or last-device state.
- Superblock feature handling is conservative. Non-zero padding in v1 metadata may be rejected unless `check_new_feature` is disabled, with an explicit data-corruption warning.
- Event counters are central to safe assembly. v1 validation consults the freshest superblock when an assembling device has an event counter one behind.
- Sysfs writes often require `CAP_SYS_ADMIN`, array locks, and sometimes full suspend. Incorrect sequencing risks races with active I/O.
- The logical block size path is new-feature sensitive: old-kernel compatibility is explicitly discussed, and users are warned about data loss risks if LBS changes are not recorded.
- `md_rdev_overlaps()` is documented as a best-effort guard, not a hard guarantee.
- Partial chunk ends inside `rdev_addable()`, so spare-add/removal logic after that point is unavailable here.

**Study Notes**

Start with the object model:

- `struct mddev` represents an array.
- `struct md_rdev` represents a component device.
- `struct md_personality` supplies RAID-level-specific behavior.
- `struct super_type` abstracts metadata formats.
- `md_submodule` is the runtime registry for personalities, bitmap types, and cluster ops.

Then trace these flows:

1. Array creation: `md_alloc()` → disk/kobject setup → sysfs registration.
2. Device import: `md_import_device()` → superblock load → `bind_rdev_to_array()`.
3. Array start: `do_md_run()` → `md_run()` → personality lookup/run → bitmap load → capacity publish.
4. Write path: `md_submit_bio()` → `md_handle_request()` → personality `make_request`.
5. Clean-to-dirty transition: `md_write_start()` → `MD_SB_CHANGE_PENDING` → `md_update_sb()`.
6. Recovery: sysfs `sync_action` → recovery flags → `md_do_sync()` → personality `sync_request`.
7. Stop path: `do_md_stop()` → `__md_stop_writes()` → `__md_stop()` → optional `export_array()`.

This file is a high-value study target for kernel block-driver lifecycle, sysfs ABI design, RAID metadata compatibility, and concurrency patterns around long-running reconfiguration.

### Chunk 2: `chunk-a7b9da0c6f90-00002-of-00002`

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
