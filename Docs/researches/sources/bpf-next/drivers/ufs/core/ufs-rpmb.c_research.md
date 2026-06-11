# Research: sources/bpf-next/drivers/ufs/core/ufs-rpmb.c

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs-rpmb.c`
- Purpose: registers OP-TEE-style RPMB devices for UFS RPMB regions and routes RPMB frames over UFS security protocol commands.
- Important symbols: `ufs_sec_submit()` builds `SECURITY_PROTOCOL_IN/OUT` CDBs; `ufs_rpmb_route_frames()` validates RPMB frame layouts by request type and issues write/result-read/read sequences; `ufs_rpmb_probe()` creates one `ufs_rpmb_dev` per nonzero region; `ufs_rpmb_remove()` unregisters them.
- Dependencies: SCSI execute path, `linux/rpmb.h`, UFS device info (`device_id`, `rpmb_region_size[]`, `rpmb_io_size`, `b_advanced_rpmb_en`), device model registration, and a private `ufs_rpmb_bus_type`.
- Integration role: exposes each RPMB region as an `rpmb_dev` backed by the UFS WLUN, but skips registration when advanced RPMB is present.
- Risks: region/device lifetime is split across `device_register()` and `rpmb_dev_register()`; `ufs_rpmb_device_release()` only unregisters the `rpmb_dev`; command sequencing differs by RPMB op and wrong frame sizing is rejected aggressively; code depends on `device_id` availability for unique IDs.
