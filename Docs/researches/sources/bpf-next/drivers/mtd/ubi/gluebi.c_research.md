# Research: sources/bpf-next/drivers/mtd/ubi/gluebi.c

Source group: `group-002349-47b1f071bb1a`
Grouped report: `Docs/researches/groups/group-002349-47b1f071bb1a_research.md`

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
