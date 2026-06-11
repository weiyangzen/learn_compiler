# Research: sources/bpf-next/drivers/base/firmware_loader/sysfs.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/sysfs.c`
- Purpose: sysfs class/device implementation for firmware fallback loading and firmware upload control surfaces.
- Important symbols: `register_sysfs_loader()`, `fw_create_instance()`, `DEVICE_ATTR(loading, ...)`, binary `data` attribute handlers, `firmware_class`, and `__fw_load_abort()`.
- Configuration behavior: `CONFIG_FW_LOADER_USER_HELPER` adds class `timeout` and uevent contents (`FIRMWARE`, `TIMEOUT`, `ASYNC`); `CONFIG_FW_UPLOAD` makes upload status/cancel/error attributes visible.
- Dependencies: `fw_lock`, `fw_priv` state machine, security post-load validation, paged-buffer growth/mapping, and optional upload helpers.
- Integration role: provides the userspace-facing ABI for the fallback mechanism created by `fallback.c` and for upload registration from `sysfs_upload.c`.
- Risks / study notes: writes to `loading` drive a state machine with values `1`, `0`, `-1`; `firmware_data_write()` requires `CAP_SYS_RAWIO`; the code supports either contiguous preallocated buffers or paged buffers; when upload mode is active, successful `loading=0` can immediately queue device programming work.
