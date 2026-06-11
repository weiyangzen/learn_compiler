## `sources/bpf-next/drivers/mtd/ubi/build.c`
Core UBI lifecycle and device-construction code. It owns global registration state, sysfs/class exposure, attach/detach entry points, boot/module parameter parsing, and the per-device initialization sequence from raw `mtd_info` to a live `ubi_device`.

Important symbols/config:
- `struct mtd_dev_param`: parsed `mtd=` parameter state (`name`, `ubi_num`, `vid_hdr_offs`, bad-block budget, fastmap toggles).
- Global registries/locks: `ubi_devices[]`, `ubi_devices_mutex`, `ubi_devices_lock`, `ubi_class`, `ubi_ctrl_cdev`, `ubi_wl_entry_slab`.
- Init/teardown path: `ubi_init()`, `ubi_init_attach()`, `ubi_attach_mtd_dev()`, `ubi_detach_mtd_dev()`, `ubi_exit()`.
- Geometry/setup helpers: `io_init()`, `get_bad_peb_limit()`, `uif_init()/uif_close()`, `autoresize()`.
- ABI-facing config: `module_param_call(mtd, ubi_mtd_param_parse, ...)`, plus `fm_autoconvert`/`fm_debug` under `CONFIG_MTD_UBI_FASTMAP`.

Dependencies/integration:
- Publishes sysfs class/device attributes and registers the control miscdevice; `cdev.c` supplies the file ops.
- Calls into attach, wear-leveling, fastmap, debugfs, ubiblock, and background-thread code defined elsewhere.
- Uses MTD notifiers (`ubi_mtd_notifier`) to auto-attach DT nodes compatible with `"linux,ubi"`.

Risks:
- Locking/refcounting is subtle: attach/detach relies on `ubi_devices_mutex`, while lookups/refcounts use `ubi_devices_lock`.
- `io_init()` rejects several flash layouts outright (multi-region, non-power-of-two I/O sizes, invalid VID placement), so attach failures are geometry-sensitive.
- Error behavior differs between built-in and module mode: built-in boot continues on some attach failures, modules preserve legacy fail-fast behavior.
- Parameter parsing is fixed-width (`MTD_PARAM_LEN_MAX`, `MTD_PARAM_MAX_COUNT`) and silently defaults several fields; malformed strings are easy to reject.

Study notes:
- Read this first for the top-level flow: `ubi_init()` -> `ubi_attach_mtd_dev()` -> `io_init()` -> `ubi_attach()` -> `uif_init()` -> debugfs/thread startup.
- Fastmap policy is decided here (`fm_disabled`, pool sizes, reservation count), even though implementation lives in `fastmap*.c`.

## `sources/bpf-next/drivers/mtd/ubi/cdev.c`
Implements the UBI userspace character-device ABI: whole-device ioctls, per-volume open/read/write/ioctl behavior, and the control device used to attach/detach MTDs.

Important symbols/config:
- Open-mode helpers: `get_exclusive()`, `revoke_exclusive()`.
- Volume file ops: `vol_cdev_open`, `vol_cdev_release`, `vol_cdev_read`, `vol_cdev_write`, `vol_cdev_ioctl`.
- Device/control ioctls: `ubi_cdev_ioctl`, `ctrl_cdev_ioctl`.
- Validators/helpers: `verify_mkvol_req()`, `verify_rsvol_req()`, `rename_volumes()`, `ubi_get_ec_info()`.

Dependencies/integration:
- Depends on the ABI in `<mtd/ubi-user.h>`.
- Uses core UBI operations from other subsystems: volume open/close, EBA read/write/unmap, resize/create/remove/rename, scrub checks, ubiblock creation/removal.
- `build.c` exposes these `file_operations` through per-device cdevs and the `ubi_ctrl` miscdevice.

Risks:
- Update and atomic-LEB-change state is persistent across writes; `vol_cdev_release()` explicitly marks interrupted updates as damage/cancel, so partial userspace sessions matter.
- Direct writes bypass the update path and require strict alignment; they are limited to dynamic volumes and enabled by `UBI_VOL_PROP_DIRECT_WRITE`.
- Most management ioctls are gated by `CAP_SYS_RESOURCE`; callers without privilege fail early.
- `rename_volumes()` is complex: it pre-opens volumes, detects duplicate ids/names, and may remove conflicting targets; busy volumes can abort the batch.

Study notes:
- The read/write path is thin glue over EBA plus volume state flags (`updating`, `changing_leb`, `direct_writes`).
- The split between `ubi_cdev_ioctl` and `ctrl_cdev_ioctl` mirrors the three UBI device types mentioned in the file header: volume cdev, UBI cdev, control cdev.

## `sources/bpf-next/drivers/mtd/ubi/debug.c`
Debug and fault-injection implementation. It provides dump helpers for on-flash metadata, creates debugfs controls per UBI device, and exposes both legacy random-failure knobs and `CONFIG_MTD_UBI_FAULT_INJECTION` hooks.

Important symbols/config:
- Dump helpers: `ubi_dump_flash`, `ubi_dump_ec_hdr`, `ubi_dump_vid_hdr`, `ubi_dump_vol_info`, `ubi_dump_vtbl_record`, `ubi_dump_av`, `ubi_dump_aeb`, `ubi_dump_mkvol_req`.
- Debugfs lifecycle: `ubi_debugfs_init()`, `ubi_debugfs_exit()`, `ubi_debugfs_init_dev()`, `ubi_debugfs_exit_dev()`.
- Debugfs I/O dispatch: `dfs_file_read()`, `dfs_file_write()`, `eraseblk_count_*`.
- Power-cut emulation: `ubi_dbg_power_cut()`.
- Under `CONFIG_MTD_UBI_FAULT_INJECTION`, `FAIL_ACTION(...)` generates `should_fail_*()` wrappers around `fault_attr`s.

Dependencies/integration:
- Uses `debugfs`, `seq_file`, and kernel fault-injection infrastructure.
- Per-device files operate by converting `inode`/`file->private_data` back into a `ubi_num` and then calling `ubi_get_device()` / `ubi_put_device()`.
- Consumed by `build.c` during global and per-device initialization.

Risks:
- Debugfs read/write dispatch compares dentry pointers against stored fields; correctness depends on debugfs setup remaining consistent.
- Fault injection can deliberately return header/data corruption cases that drive unusual recovery paths in I/O and fastmap code.
- `detailed_erase_block_info` reads wear-level state under `wl_lock`; useful for diagnostics, but tightly coupled to WL internals.

Study notes:
- This file is operationally important for reproducing rare corruption/recovery cases.
- The random power-cut counter path (`power_cut_min/max/counter`) is separate from the more explicit fault-injection masks in `debug.h`.

## `sources/bpf-next/drivers/mtd/ubi/debug.h`
Public debug/fault-injection header for the UBI subsystem. It defines assertion/logging helpers, declares debugfs/dump APIs, and centralizes the inline predicates used by the I/O path to decide whether to simulate failures.

Important symbols/config:
- `ubi_assert`, `ubi_dbg_msg`, and category macros `dbg_gen`, `dbg_eba`, `dbg_wl`, `dbg_io`, `dbg_bld`.
- Legacy stochastic injectors: `ubi_dbg_bitflip`, `ubi_dbg_write_failure`, `ubi_dbg_erase_failure`.
- Bitmask-controlled fault classes: `MASK_POWER_CUT_*`, `MASK_BITFLIPS`, `MASK_ECCERR`, `MASK_READ_FAILURE*`, `MASK_WRITE_FAILURE`, `MASK_ERASE_FAILURE`, `MASK_IO_FF_*`, `MASK_BAD_HDR_*`.
- Inline decision helpers: `ubi_dbg_is_power_cut`, `ubi_dbg_is_bitflip`, `ubi_dbg_is_write_failure`, `ubi_dbg_is_erase_failure`, `ubi_dbg_is_read_failure`, `ubi_dbg_is_ff`, `ubi_dbg_is_bad_hdr`, etc.
- Debug-state accessors: `ubi_dbg_is_bgt_disabled`, `ubi_dbg_chk_io`, `ubi_dbg_chk_gen`, `ubi_dbg_chk_fastmap`, `ubi_enable_dbg_chk_fastmap`.

Dependencies/integration:
- Included widely through `ubi.h`; it is the policy layer consumed by low-level I/O, fastmap, and WL code.
- When `CONFIG_MTD_UBI_FAULT_INJECTION` is off, the injected-failure helpers collapse to `false`, preserving low runtime cost.

Risks:
- The subsystem effectively has two fault-injection mechanisms: older random booleans in `ubi->dbg` and the newer mask + fault-attr system; callers may need to understand both.
- `ubi_assert` only logs/stack-dumps; it does not stop execution, so invariant violations may continue into later corruption paths.

Study notes:
- This header explains many “why did the I/O path suddenly return synthetic corruption?” cases.
- The caller bitmasks are ABI-like inside UBI: code elsewhere must pass the right `MASK_*` selector to get targeted failures.

## `sources/bpf-next/drivers/mtd/ubi/eba.c`
Implements the Eraseblock Association layer: the in-memory LEB->PEB mapping table, per-LEB lock tree, logical read/write/unmap semantics, atomic LEB replacement, and interaction with wear leveling and fastmap during mapping changes.

Important symbols/config:
- Mapping structures: `struct ubi_eba_entry`, `struct ubi_eba_table`.
- Lock-tree machinery: `ltree_lookup`, `ltree_add_entry`, `leb_read_lock/unlock`, `leb_write_lock/trylock/unlock`.
- Mapping APIs: `ubi_eba_is_mapped`, `ubi_eba_get_ldesc`, `ubi_eba_create_table`, `ubi_eba_replace_table`.
- I/O entry points: `ubi_eba_read_leb`, `ubi_eba_read_leb_sg`, `ubi_eba_write_leb`, `ubi_eba_write_leb_st`, `ubi_eba_atomic_leb_change`, `ubi_eba_unmap_leb`.
- Recovery/move helpers: `check_mapping` (fastmap fixup), `recover_peb`, `try_write_vid_and_data`, `ubi_eba_copy_leb`, `ubi_eba_init`.

Dependencies/integration:
- Consumes MTD I/O helpers, CRC32, WL allocation/return/scrub APIs, fastmap semaphores (`fm_eba_sem`), and volume metadata from attach-time structures.
- `cdev.c` volume read/write/ioctl paths land here for actual LEB operations.
- `fastmap.c` serializes mapping snapshots via `ubi_eba_get_ldesc()` and validates mappings with `checkmap`.

Risks:
- Concurrency is central: per-LEB rwsems, `ltree_lock`, `buf_mutex`, `volumes_lock`, `alc_mutex`, and `fm_eba_sem` must compose correctly.
- Fastmap attach can leave stale mappings; `check_mapping()` repairs them lazily on first read/write.
- Many write failures trigger recovery by remapping to a fresh PEB; fatal paths flip the whole device to read-only mode.
- Static-volume reads may escalate to CRC checking after ECC symptoms; dynamic volumes do not enforce the same data-CRC contract.

Study notes:
- The best mental model is “EBA owns logical addressability, WL owns physical block supply.”
- `ubi_eba_copy_leb()` is particularly important for wear leveling: it must avoid races with volume deletion and cannot block on LEB locks indefinitely.

## `sources/bpf-next/drivers/mtd/ubi/fastmap-wl.c`
Bridges fastmap with wear leveling. It manages the fastmap user/WL PEB pools, anchor selection, asynchronous fastmap refresh scheduling, and special PEB allocation/return rules required while fastmap is enabled.

Important symbols/config:
- Workqueue hook: `update_fastmap_work_fn`.
- Anchor/pool helpers: `find_anchor_wl_entry`, `return_unused_pool_pebs`, `ubi_wl_get_fm_peb`, `ubi_refill_pools_and_lock`.
- Supply logic: `wait_free_pebs_for_pool`, `left_free_count`, `can_fill_pools`, `produce_free_peb`, `ubi_wl_get_peb`.
- WL-internal pool use: `next_peb_for_wl`, `get_peb_for_wl`, `need_wear_leveling`.
- Fastmap lifecycle helpers: `ubi_ensure_anchor_pebs`, `ubi_wl_put_fm_peb`, `ubi_is_erase_work`, `ubi_fastmap_close`, `may_reserve_for_fm`.

Dependencies/integration:
- Depends on WL tree helpers (`wl_tree_add`, `find_mean_wl_entry`, `find_wl_entry`, `schedule_erase`, `wear_leveling_worker`, `do_work`) defined elsewhere.
- `fastmap.c` calls into this layer for fastmap block allocation and refresh orchestration.
- Uses the fastmap synchronization trio: `fm_protect`, `work_sem`, `fm_eba_sem`.

Risks:
- Pool refilling temporarily returns pool PEBs back to the free tree, rebuilds both pools, and may swap the anchor; this is lock-sensitive.
- `ubi_wl_get_peb()` may force a fastmap update when pools are exhausted, so ordinary PEB allocation can indirectly trigger metadata writes.
- Several paths degrade to `-ENOSPC` if pool/anchor refresh cannot make progress; failure handling must be read alongside `ubi_update_fastmap()`.

Study notes:
- This file is the policy layer that keeps fastmap cheap at runtime by pre-reserving candidate PEBs.
- Distinguish the two pools: `fm_pool` is for ordinary allocations that must stay fastmap-safe; `fm_wl_pool` is for WL/internal work.

## `sources/bpf-next/drivers/mtd/ubi/fastmap.c`
Fastmap serialization/deserialization logic. It reconstructs attach information from on-flash fastmap metadata, validates pool/volume/EBA consistency, and writes updated fastmaps after topology or pool changes.

Important symbols/config:
- Sizing/serialization helpers: `ubi_calc_fm_size`, `new_fm_vbuf`, `count_fastmap_pebs`.
- Attach-side builders: `add_aeb`, `add_vol`, `assign_aeb_to_av`, `update_vol`, `process_pool_aeb`, `scan_pool`, `ubi_attach_fastmap`, `find_fm_anchor`, `clone_aeb`, `ubi_scan_fastmap`.
- Runtime helpers: `ubi_fastmap_init_checkmap`, `ubi_fastmap_destroy_checkmap`.
- Write/update path: `ubi_write_fastmap`, `invalidate_fastmap`, `return_fm_pebs`, `ubi_update_fastmap`.
- Debug-only coverage tracking: `init_seen`, `set_seen`, `self_check_seen`.

Dependencies/integration:
- Consumes many on-flash structures from `ubi.h`/media headers (`ubi_fm_sb`, `ubi_fm_hdr`, `ubi_fm_scan_pool`, `ubi_fm_eba`, etc.).
- Uses EBA snapshots, WL tree iteration, protected/used/free/scrub queues, and the fastmap pool machinery from `fastmap-wl.c`.
- `build.c` allocates `ubi->fm_buf` and seeds `fm_disabled`; `eba.c` uses `checkmap` bitmaps created here after fast attach.

Risks:
- The format is self-validating but fragile: wrong magic/version/CRC/pool sizes/image sequence immediately falls back to full scan.
- `scan_pool()` must reconcile post-fastmap mutations, especially free/unmapped PEBs and newer duplicate LEB versions.
- `ubi_update_fastmap()` has a complex recovery path: on write failure it tries to invalidate the current fastmap; if that also fails the device is forced read-only.
- Consistency checks intentionally warn/fail if fastmap “loses” PEBs, because later WL init cannot safely recover.

Study notes:
- Read attach-side and write-side together; the data model is symmetric but not identical because attach also merges pool deltas.
- Fastmap’s purpose is not just speeding boot scans; it also changes runtime invariants, which is why `checkmap` and pool maintenance exist.

## `sources/bpf-next/drivers/mtd/ubi/gluebi.c`
Implements “gluebi”, an MTD emulation layer on top of UBI volumes. It creates fake `MTD_UBIVOLUME` devices so legacy MTD-oriented software can operate on UBI-backed storage.

Important symbols/config:
- `struct gluebi_device`: wraps `mtd_info`, refcount, `ubi_volume_desc`, and `(ubi_num, vol_id)` identity.
- Device registry/lock: `gluebi_devices`, `devices_mutex`, `find_gluebi_nolock`.
- MTD ops: `gluebi_get_device`, `gluebi_put_device`, `gluebi_read`, `gluebi_write`, `gluebi_erase`.
- Volume-notifier handlers: `gluebi_create`, `gluebi_remove`, `gluebi_updated`, `gluebi_resized`, `gluebi_notify`.
- Module hooks: `ubi_gluebi_init`, `ubi_gluebi_exit`.

Dependencies/integration:
- Subscribes to UBI volume notifications via `ubi_register_volume_notifier()`.
- Translates MTD operations into UBI APIs: `ubi_read`, `ubi_leb_write`, `ubi_leb_unmap`, `ubi_leb_erase`, `ubi_open_volume`.
- Presents emulated devices with `writesize = di->min_io_size` and `erasesize = vi->usable_leb_size`.

Risks:
- MTD concurrency semantics are coarser than UBI’s; gluebi handles this by keeping a single `ubi_volume_desc` open and refcounting at the emulation layer.
- Writes and erases enforce UBI alignment rules, so legacy callers that assume looser MTD behavior may fail with `-EINVAL`.
- Removal refuses busy gluebi devices (`refcnt != 0`), so notifier-driven cleanup can be delayed by outstanding MTD users.

Study notes:
- Dynamic vs static volume sizing matters: dynamic MTD size is full usable capacity, static MTD size shrinks to `used_bytes`.
- This file is purely an adapter layer; it does not implement wear leveling, metadata, or mapping logic itself.
