# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`
- Purpose: GMC v11 driver block for GC 11.x hardware, analogous to v10 but updated for newer hubs, fault paths, and VMID/PASID mapping.
- Important symbols/config: `gmc_v11_0_ip_funcs`, `gmc_v11_0_gmc_funcs`, `gmc_v11_0_set_gfxhub_funcs`, `gmc_v11_0_flush_gpu_tlb`, `gmc_v11_0_process_interrupt`.
- Dependencies: gfxhub v3.0/v3.0.3/v11.5.0, mmhub v3.x, athub v3.0, UMC v8.10, MES/KIQ, SOC21 client IDs, SR-IOV and reset/runpm state.
- Integration role: dispatches per-IP backends, sets up VM interrupt handling, sizes VM space, initializes memory manager, and controls GART lifecycle.
- Risks: unlike v10, `gmc_v11_0_gart_enable` only enables MMHUB here; GFXHUB programming is absent in this visible file, so understanding full GC-path behavior requires the unavailable surrounding architecture. Fault-disable logic special-cases suspend/runpm/reset.
- Study notes: notable change is VRAM placement using `mmhub.funcs->get_fb_location()` rather than gfxhub, reflecting a shift in which hub owns authoritative FB location.
