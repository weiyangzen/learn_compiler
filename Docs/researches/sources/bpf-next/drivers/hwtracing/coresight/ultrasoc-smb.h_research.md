# Research: sources/bpf-next/drivers/hwtracing/coresight/ultrasoc-smb.h

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/ultrasoc-smb.h`
- Purpose: UltraSoC SMB register definitions, default configuration values, buffer structures, and driver-private state.
- Important symbols: SMB global/logical-buffer register offsets, default config macros (`SMB_GLB_CFG_DEFAULT`, `SMB_LB_CFG_LO_DEFAULT`, `SMB_GLB_INT_CFG`, `SMB_LB_INT_CTRL_CFG`), `struct smb_data_buffer`, `struct smb_drv_data`.
- Dependencies/integration: used solely by `ultrasoc-smb.c`; depends on generic kernel bitfield helpers and miscdevice/spinlock types.
- Risks/study notes: the default macros effectively encode the driver’s hardware policy; there is no alternative configuration path in the visible code. `buf_hw_base` is treated as 32-bit physical state.
