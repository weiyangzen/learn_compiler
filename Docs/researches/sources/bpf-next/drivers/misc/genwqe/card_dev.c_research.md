# Research: sources/bpf-next/drivers/misc/genwqe/card_dev.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/genwqe/card_dev.c`
- Purpose: `/dev/genwqe*` character-device interface for userspace control, including register IO, DDCB execution, flash update/read, DMA buffer `mmap()`, and user-memory pinning/fixups.
- Important symbols/configuration: file-tracking helpers (`genwqe_add_file`, `genwqe_del_file`), DMA map/pin tracking lists, `genwqe_mmap()` for coherent DMA buffers, `ddcb_cmd_fixups()` for ATS/user-address translation into flat DMA or generated SGLs, and `genwqe_ioctl()` dispatch for all user APIs.
- Dependencies/integration: calls queue execution functions from `card_ddcb.c`; uses mapping/SGL helpers from `card_utils.c`; exposes sysfs/debugfs-backed `struct genwqe_dev` created via `genwqe_device_create()`. Flash paths construct DDCBs directly using the layout from `card_ddcb.h`.
- Risks/study notes: user-pointer handling is the main risk surface. Fixups mutate command ASIV in place, so copy-back intentionally excludes ASIV; cleanup on partial failures is important and handled by `ddcb_cmd_cleanup()`. Flash IO is version-conditional and mixes raw endian stores into ASIV fields, so it is worth tracing carefully when studying compatibility.
