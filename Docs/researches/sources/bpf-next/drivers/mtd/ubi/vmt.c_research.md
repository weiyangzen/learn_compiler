# Research: sources/bpf-next/drivers/mtd/ubi/vmt.c

Source group: `group-002350-de5cace01113`
Grouped report: `Docs/researches/groups/group-002350-de5cace01113_research.md`

## `sources/bpf-next/drivers/mtd/ubi/vmt.c`
- Purpose: runtime volume-management layer for create/remove/resize/rename, plus sysfs attribute exposure for volumes.
- Important symbols/configuration: sysfs attributes (`reserved_ebs`, `type`, `name`, `corrupted`, `alignment`, `usable_eb_size`, `data_bytes`, `upd_marker`), `ubi_create_volume()`, `ubi_remove_volume()`, `ubi_resize_volume()`, `ubi_rename_volumes()`, `ubi_add_volume()`, `ubi_free_volume()`, and debug-only `self_check_volume(s)`.
- Dependencies: volume-table writes via `ubi_change_vtbl_record()` / `ubi_vtbl_rename_volumes()`, EBA table creation/copy/replace/destroy, WL flushing/unmapping, device/cdev registration APIs, notifier emission through `ubi_volume_notify()`.
- Integration role: this is the control-plane implementation behind volume lifecycle operations. It updates RAM state, char devices, sysfs state, and on-flash volume table in coordinated steps.
- Risks: ordering is subtle. `ubi_remove_volume()` marks `is_dead` before notifier emission to block new references; failure after that can restore `ubi->volumes[vol_id]` but does not obviously clear `is_dead`, so this path deserves close review. `ubi_create_volume()` computes `used_ebs` for static volumes from `vol->used_bytes`, which is not initialized here and therefore yields an empty static volume by construction. Resize rollback logic swaps EBA tables under lock and is easy to misread.
- Study notes: `find_volume_fwnode()` ties UBI volumes to firmware-described child nodes named under `"volumes"`, matching either `volname` or `volid`. Sysfs show handlers explicitly defend against removal races with `ref_count` pinning.
