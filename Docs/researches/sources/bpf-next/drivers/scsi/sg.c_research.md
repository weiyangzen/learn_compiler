# Research: sources/bpf-next/drivers/scsi/sg.c

Source group: `group-003278-4690b217f117`
Grouped report: `Docs/researches/groups/group-003278-4690b217f117_research.md`

## `sources/bpf-next/drivers/scsi/sg.c`
Purpose: character-device SCSI generic driver (`sg`) that exposes per-device file descriptors, async request queuing, `SG_IO` ioctl, legacy `read()`/`write()` SCSI passthrough, `mmap()` of reserved buffers, sysfs/proc registration, and device attach/detach plumbing.

Important symbols/configuration: `Sg_device`, `Sg_fd`, `Sg_request`, and `Sg_scatter_hold` are the core lifetime/state containers; `sg_open`/`sg_release`, `sg_read`/`sg_write`, `sg_ioctl_common`, `sg_poll`, `sg_mmap`, `sg_rq_end_io`, `sg_start_req`, and `sg_finish_rem_req` define the user API and request lifecycle. Global knobs are `def_reserved_size`, `sg_allow_dio`, `scatter_elem_sz`, module params, and optional `/proc/scsi/sg/*` handlers under `CONFIG_SCSI_PROC_FS`.

Dependencies/integration: built on the Linux SCSI midlayer, block request API (`scsi_alloc_request`, `blk_execute_rq_nowait`, `blk_rq_map_user_io`), char-device/sysfs/procfs infrastructure, and compat ioctl handling. Device discovery is via `class_interface` callbacks (`sg_add_device`, `sg_remove_device`) tied to `scsi_register_interface`.

Risks: the legacy `read()`/`write()` passthrough is explicitly called unsafe; `sg_check_file_access()` mitigates credential-context abuse but the compatibility path still carries subtle usercopy and privilege-surface complexity. Concurrency is intricate: detach races, `kref` ownership, request list locking, deferred cleanup in workqueues, and reserve-buffer reuse (`res_in_use`) are all easy bug surfaces. Scatter/gather allocation and mmap reserve handling are also sensitive to alignment, allocation failure, and cleanup ordering.

Study notes: follow one request end-to-end through `sg_add_request` → `sg_new_write`/`sg_common_write` → `sg_start_req` → `sg_rq_end_io` → `sg_new_read`/`sg_finish_rem_req`/`sg_remove_request`. Separately trace device/fd lifetime via `sg_add_device`/`sg_alloc`, `sg_add_sfp`, `sg_remove_sfp`, and `sg_device_destroy`. The procfs block is diagnostic/control only and is gated by config.
