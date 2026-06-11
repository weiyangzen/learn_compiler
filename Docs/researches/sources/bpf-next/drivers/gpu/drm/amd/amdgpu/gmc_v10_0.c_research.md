# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v10_0.c

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v10_0.c`
- Purpose: GMC v10 top-level driver block for Navi10-era devices: selects mmhub/gfxhub backends, initializes VRAM/GART, manages VM fault interrupts, and implements TLB flush/PTE/PDE encoding.
- Important symbols/config: `gmc_v10_0_ip_funcs`, `gmc_v10_0_gmc_funcs`, `gmc_v10_0_flush_gpu_tlb`, `gmc_v10_0_process_interrupt`, `gmc_v10_0_set_gfxhub_funcs`, `gmc_v10_0_sw_init`/`hw_init`.
- Dependencies: many subsystem hooks (`amdgpu_irq`, `amdgpu_vm_manager`, `amdgpu_gart`, RAS/UMC, ATHUB/MMHUB/GFXHUB backends), SOC15 IH client IDs, KIQ/MES availability, SR-IOV, XGMI-aware VRAM placement.
- Integration role: central coordinator between generic DRM/AMDGPU infrastructure and versioned hub implementations; it decides which backend function tables drive actual register programming.
- Risks: TLB invalidation has multiple transport paths (firmware/KIQ vs raw register access) and semaphore-based workarounds; bugs here become system-wide VM hangs. `gmc_v10_0_vram_gtt_location` adds XGMI node offsets, so wrong XGMI info propagates into VRAM placement.
- Study notes: read this together with `gfxhub_v2_0.c` and `gfxhub_v2_1.c`; GMC owns policy and lifecycle, gfxhub owns register sequences.
