# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sched.c

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sched.c`
Purpose: implements the DRM ioctl that overrides scheduling priority for all contexts in a file descriptor or a single context. Important symbols are `amdgpu_sched_process_priority_override`, `amdgpu_sched_context_priority_override`, and `amdgpu_sched_ioctl`. Dependencies/integration: uses `amdgpu_file_to_fpriv`, `amdgpu_ctx_get/put`, `amdgpu_ctx_priority_override`, the per-file `ctx_mgr`, and the UAPI union `drm_amdgpu_sched`. Risks/study notes: the ioctl intentionally validates the op before its payload, operates under the context-manager mutex for process-wide overrides, and only covers two override operations visible here.
