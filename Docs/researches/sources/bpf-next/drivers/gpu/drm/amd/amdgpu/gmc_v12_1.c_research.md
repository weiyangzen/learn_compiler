# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v12_1.c

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v12_1.c`
- Purpose: gfx12.1-specific GMC overrides, mainly for multi-hub/XCC VM fault handling, PASID lookup, TLB invalidation, and coherence-sensitive PTE programming.
- Important symbols/config: `gmc_v12_1_gmc_funcs`, `gmc_v12_1_irq_funcs`, `gmc_v12_1_process_interrupt`, `gmc_v12_1_flush_gpu_tlb_pasid`, `gmc_v12_1_get_coherence_flags`, `gmc_v12_1_init_vram_info`.
- Dependencies: multi-hub `adev->vmhubs_mask`, XCC-aware register access (`RREG32_XCC`/`WREG32_XCC`), IH retry CAM delegation, KFD fast-path hooks, MES invalidation, new OSSSYS 7.1 VMID LUT indexing, BO flags such as `AMDGPU_GEM_CREATE_EXT_COHERENT`.
- Integration role: plugged in by `gmc_v12_0_early_init` for `IP_VERSION(12, 1, 0)` to replace generic flush/PTE/IRQ behavior with multi-XCC-aware logic.
- Risks: retry-fault handling is complex and split between CAM-enabled and software-filtered paths; ordering mistakes can duplicate or lose recoverable faults. `gmc_v12_1_init_vram_info` is explicitly a TODO stub with hardcoded HBM4 and width.
- Study notes: the most interesting new behavior is coherence policy: local vs remote VRAM, revision-dependent MTYPE defaults, snooping, and bus atomics are derived per-BO.
