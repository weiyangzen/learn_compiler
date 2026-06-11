# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_bcast.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_bcast.h`
Purpose: tiny interface for the broadcast block. Important symbols: lifecycle hooks plus `lima_bcast_enable()`, `lima_bcast_mask_irq()`, and `lima_bcast_reset()`. Integration role: lets `lima_device.c` and `lima_pp.c` treat broadcast like another IP block. Study note: API shape mirrors other IP modules.
