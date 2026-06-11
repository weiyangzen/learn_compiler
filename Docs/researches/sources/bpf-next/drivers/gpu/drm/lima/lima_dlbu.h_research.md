# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_dlbu.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_dlbu.h`
Purpose: small DLBU public API. Important symbols: enable/disable, register write, and lifecycle hooks. Integration role: called from device bring-up and PP execution. Study note: the API is intentionally minimal because DLBU state is mostly task-driven.
