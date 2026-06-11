# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_job.h

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_job.h`
Defines `struct amdgpu_job`, scheduler/job helper macros, internal kernel job IDs, and public allocation/submission APIs. The structure packages VM state, explicit sync, HW fences, gang-submit linkage, per-job resources, user fences, shadow/CSA/GDS addresses, and a flexible array of IBs.

This header is the main submission-side ABI between CS parsing, VM code, ring code, and the DRM scheduler backend. Important symbols are `AMDGPU_PREAMBLE_*`, `AMDGPU_KERNEL_JOB_ID_*`, and `AMDGPU_FENCE_MES_QUEUE_ID_MASK` consumers elsewhere. Study note: `amdgpu_job_ring()` assumes `base.entity` is valid, so direct-submit users must avoid it.
