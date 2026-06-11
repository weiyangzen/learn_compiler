# Research: sources/bpf-next/drivers/s390/block/dcssblk.c

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/block/dcssblk.c`
- Purpose: block driver that exposes DCSS memory segments as block devices, with optional DAX when alignment permits.
- Important symbols/config: module param `segments`; sysfs attributes `add`, `remove`, `shared`, `save`, `seglist`; core structs `dcssblk_dev_info` and `segment_info`; `dcssblk_submit_bio`; DAX ops via `dcssblk_dax_ops`.
- Dependencies/integration: integrates with `segment_load/modify_shared/unload/save` from `asm/extmem.h`, blk layer `blk_alloc_disk`, sysfs/device model, and dev_pagemap/DAX plumbing.
- Risks/study notes: I/O requires 4K/page alignment and bypasses normal request-merging by doing direct `memcpy` to/from `__va(start)`; shared/exclusive mode changes can forcibly remove the device on failure; minor allocation is a linear search across all minors; multi-segment devices must be contiguous and type-compatible.
