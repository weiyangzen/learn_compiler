# Research: sources/bpf-next/drivers/base/firmware_loader/sysfs_upload.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/sysfs_upload.c`
- Purpose: supports user-initiated firmware upload/programming through the firmware sysfs class.
- Important symbols: upload status/error string tables, `fw_upload_start()`, `fw_upload_main()`, `firmware_upload_register()`, `firmware_upload_unregister()`, visibility callback `fw_upload_is_visible()`, and device attributes `status`, `error`, `cancel`, `remaining_size`.
- Execution model: userspace writes firmware data via generic `sysfs.c` paths, then a worker thread runs `prepare -> write loop -> poll_complete -> cleanup` through driver-provided `fw_upload_ops`.
- Dependencies: `struct fw_upload_priv` from `sysfs_upload.h`, common `fw_lock`/paged-buffer helpers, module refcounting, and device lifetime of the parent device.
- Integration role: optional extension on top of firmware sysfs devices for persistent update workflows rather than one-shot load-and-return firmware blobs.
- Risks / study notes: upload registration allocates a distinct `fw_sysfs` instance with `FW_OPT_NOCACHE`; unregister must cancel/flush in-progress work before `device_unregister()` completes; `remaining_size` is intentionally preserved on failure for debugging.
