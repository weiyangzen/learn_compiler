# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd.c

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd.c`
Purpose: bridge layer between AMDGPU and KFD/ROCm compute runtime, covering device probe/init, memory management helpers, reset/suspend/resume hooks, doorbell sharing, queue submission, and compute-specific queries.

Important symbols/configuration:
- Global KFD lifecycle:
  - `amdgpu_amdkfd_init/fini`
  - global `amdgpu_amdkfd_total_mem_size`
  - `kfd_initialized`
- Device lifecycle:
  - `amdgpu_amdkfd_device_probe`
  - `amdgpu_amdkfd_device_init`
  - `amdgpu_amdkfd_device_fini_sw`
  - DRM client creation via `amdgpu_amdkfd_drm_client_create`
- Reset integration:
  - async work `amdgpu_amdkfd_reset_work`
  - `amdgpu_amdkfd_pre_reset`, `amdgpu_amdkfd_post_reset`, `amdgpu_amdkfd_gpu_reset`
- Resource/memory helpers:
  - `amdgpu_doorbell_get_kfd_info`
  - `amdgpu_amdkfd_alloc_kernel_mem/free_kernel_mem`
  - `amdgpu_amdkfd_alloc_gws/free_gws`
  - `amdgpu_amdkfd_get_dmabuf_info`
  - `amdgpu_amdkfd_xcp_memory_size`
- Runtime queries/actions:
  - firmware version lookup
  - local memory info
  - PCIe bandwidth estimate
  - direct IB submission
  - compute idle/GFXOFF control
  - HIQ unmap
  - KFD scheduling helpers

Dependencies/integration:
- Depends on KFD entrypoints `kgd2kfd_*`, doorbell state, GFX/SDMA topology, VM manager, RAS/UMC/reset domains, and DRM client infrastructure.
- Uses `adev->kfd`, `adev->doorbell`, `adev->gfx`, `adev->sdma`, `adev->gmc`, `adev->xcp_mgr`, `adev->reset_domain`.
- Bridges graphics driver objects (`amdgpu_bo`, `amdgpu_job`, `amdgpu_ring`) to compute runtime expectations.

Risks:
- Global `amdgpu_amdkfd_total_mem_size` is incrementally updated per device; correctness depends on balanced init/fini across probe failures and hot-unplug paths.
- Doorbell ownership differs sharply when `enable_mes` is true: KFD no longer gets aperture size/offset details.
- `amdgpu_amdkfd_submit_ib` submits a raw IB and waits synchronously; error handling is narrow and intended for controlled KFD-side operations, not general graphics paths.
- `amdgpu_amdkfd_unmap_hiq` allocates temporary `ring`/`ring_funcs` objects to drive KIQ unmap; unusual pattern, worth auditing for lifetime assumptions.
- Many helpers early-return if `adev->kfd.dev` or `init_complete` is absent, so behavior depends heavily on initialization phase.

Study notes:
- This file is the main glue between AMDGPU and the compute stack, not the compute implementation itself.
- Key conceptual areas: doorbell partitioning, VMID/queue sharing, reset coordination, and how KFD reuses AMDGPU BO/ring/job infrastructure.
