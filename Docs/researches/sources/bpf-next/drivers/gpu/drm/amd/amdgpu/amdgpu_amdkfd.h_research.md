# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd.h

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd.h`
- Purpose: central private interface between `amdgpu` and `amdkfd`, defining shared structs, enums, macros, and the full cross-module API surface.
- Important symbols/configuration: `kgd_mem`, `kfd_mem_attachment`, `amdgpu_amdkfd_fence`, `amdgpu_kfd_dev`, `amdkfd_process_info`, `kgd_engine_type`, `read_user_wptr`, `drm_priv_to_vm`, `KFD_XCP_MEM_ID`, plus many GPUVM/memory/reset/scheduler/RAS/CRIU entry points.
- Dependencies/integration: pulls in DRM, MM, HMM, VM, sync, XCP, topology, and `kgd_kfd_interface.h`; `CONFIG_HSA_AMD`, `CONFIG_HSA_AMD_SVM`, and `CONFIG_DEBUG_FS` gate real implementations vs inline stubs.
- Risks/study notes: this header is effectively the internal contract boundary; many stubs return success-like values when HSA is disabled, so call sites must be config-aware; `read_user_wptr` exists specifically to avoid lock/page-fault cycles and is critical to understand before tracing queue load paths.
