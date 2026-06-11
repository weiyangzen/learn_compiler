# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sched.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sched.h`
Purpose: minimal scheduler-facing header for the priority conversion helper and the scheduler ioctl entrypoint. Important symbols are `amdgpu_to_sched_priority` and `amdgpu_sched_ioctl`. Integration role: this is a narrow bridge between UAPI/DRM core and AMDGPU’s scheduling policy code. Study note: most scheduler behavior is elsewhere; this header mainly signals that priority translation is part of the public internal interface.
