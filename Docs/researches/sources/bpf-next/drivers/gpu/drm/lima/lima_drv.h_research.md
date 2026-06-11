# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_drv.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_drv.h`
Purpose: shared driver-private structs and exported module parameters. Important symbols: `struct lima_drm_priv` holding per-file VM and context manager, `struct lima_submit` passed into GEM submit, and `struct lima_compatible` for DT match data. Integration role: bridges ioctl layer with GEM/scheduler/VM code. Study note: `lima_submit` is the key handoff object for job submission.
