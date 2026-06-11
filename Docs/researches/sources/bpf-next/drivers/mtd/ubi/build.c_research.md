# Research: sources/bpf-next/drivers/mtd/ubi/build.c

Source group: `group-002349-47b1f071bb1a`
Grouped report: `Docs/researches/groups/group-002349-47b1f071bb1a_research.md`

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
