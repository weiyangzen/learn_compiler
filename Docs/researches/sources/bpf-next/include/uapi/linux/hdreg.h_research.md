# Research: sources/bpf-next/include/uapi/linux/hdreg.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hdreg.h`
Purpose: Extensive legacy IDE/ATA userspace ABI for raw taskfiles, drive identify data, and many drive-control ioctls.
Important symbols: taskfile header sizes and flags, `ide_reg_valid_t`, `ide_task_request_t`, `hd_drive_cmd_hdr`, many ATA command constants (`WIN_*`, `SMART_*`, `SETFEATURES_*`), geometry struct `hd_geometry`, ioctl numbers `HDIO_*`, and legacy `struct hd_driveid`.
Dependencies/integration: Includes `<linux/types.h>` and conditionally exposes many non-kernel-only types. Used by low-level disk utilities interacting with old IDE interfaces.
Risks/study notes: This header is packed with legacy behavior and conditional exposure under `__KERNEL__`; userspace compatibility depends on exact field order in `hd_driveid`. Many comments explicitly note obsolete or broken interfaces, which is important for maintenance triage.
