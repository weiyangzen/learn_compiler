# Research: sources/bpf-next/include/uapi/linux/surface_aggregator/dtx.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/surface_aggregator/dtx.h`
Purpose: userspace control/event ABI for Surface Book detachment (DTX). Important symbols: categorized status/error encoding macros, device/base/latch state constants, event structs/enums, `struct sdtx_base_info`, and latch/event/query ioctls; depends on `<linux/ioctl.h>` and `<linux/types.h>`. Integration role: user-space orchestrates detach workflows and reads asynchronous events from the misc device. Risks/study: status values mix category and code in one field, parsers must handle unknown event codes gracefully, and packed structs freeze wire layout.
