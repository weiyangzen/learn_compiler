# Research: sources/bpf-next/drivers/remoteproc/remoteproc_cdev.c

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/remoteproc_cdev.c`
- Purpose: Character-device control interface for remoteproc instances.
- Important symbols/configuration: `rproc_cdev_write()` accepts plain-text commands `"start"`, `"stop"`, and `"detach"` and dispatches to `rproc_boot()`, `rproc_shutdown()`, and `rproc_detach()`. `rproc_device_ioctl()` supports `RPROC_SET_SHUTDOWN_ON_RELEASE` and `RPROC_GET_SHUTDOWN_ON_RELEASE`. `rproc_cdev_release()` optionally stops/detaches the processor when the fd closes if `cdev_put_on_release` is set. `rproc_char_device_add()` binds each `struct rproc` to a `cdev` using the global major allocated by `rproc_init_cdev()`.
- Dependencies: VFS/cdev APIs, `uapi/linux/remoteproc_cdev.h`, remoteproc core internals.
- Integration role: User-kernel ABI layer for remoteproc management outside sysfs/debugfs.
- Risks and study notes: The write ABI is intentionally tiny and string-based; partial/extra bytes matter because matching uses `strncmp(cmd, "...", len)`. There is no newline stripping, so userspace must send exact command text or compatible prefixes. Device count is capped by `NUM_RPROC_DEVICES` 64.
