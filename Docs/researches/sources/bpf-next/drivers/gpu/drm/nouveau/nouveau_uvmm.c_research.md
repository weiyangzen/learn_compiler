# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_uvmm.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_uvmm.c`
Purpose: implements nouveau user-visible GPU virtual memory management, including sparse regions, map/unmap/remap state machines, asynchronous bind jobs, BO-wide remap on migration, and VM init/bind ioctls. Important symbols: `nouveau_uvma_region_*`, `nouveau_uvmm_sm_*`, `select_page_shift()`, `nouveau_uvmm_bind_job_*`, `nouveau_uvmm_ioctl_vm_init`, `nouveau_uvmm_ioctl_vm_bind`, `nouveau_uvmm_bo_map_all/unmap_all`, `nouveau_uvmm_fini`. Dependencies/integration: deeply tied to `drm_gpuvm`, `drm_exec`, GEM `dma_resv`, nouveau scheduler jobs, `nvif_vmm_raw_*`, and BO validation. Risks/study notes: this file is the core correctness hotspot; unwind logic, dirty sparse-region coordination, and “cannot fail anymore” transitions after GPUVA link/unlink should be studied carefully for race and rollback guarantees.
