# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v3_0.c

Source group: `group-001356-28b656a820f0`
Grouped report: `Docs/researches/groups/group-001356-28b656a820f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v3_0.c`
- Purpose: SDMA v3.x IP block for VI-era ASICs (Tonga/Fiji/Polaris/Carrizo/Stoney). It owns firmware loading, ring bring-up, VM PTE programming, buffer copy/fill helpers, IRQ handling, clock-gating, and soft-reset plumbing for SDMA0/1.
- Important symbols/config: `sdma_offsets[]` maps logical instance to MMIO offset; large `golden_settings_*` and `*_mgcg_cgcg_init[]` tables encode per-ASIC register programming; `MODULE_FIRMWARE(...)` ties chip names to `*_sdma.bin` assets; `sdma_v3_0_ip_block` and `sdma_v3_1_ip_block` export the IP descriptors.
- Ring model: one gfx ring per SDMA instance, 32-bit wptr/rptr handling, optional doorbell or pollmem mode, 8-DW IB alignment, optional “burst NOP” enabled when firmware `feature_version >= 20`. `sdma_v3_0_ring_funcs` wires fence, VM flush, HDP flush, IB submission, tests, and register write packets into the generic amdgpu scheduler.
- VM/buffer integration: `sdma_v3_0_vm_*` functions emit SDMA packets for copying/writing/generated PTE/PDEs; `sdma_v3_0_buffer_funcs` registers linear copy/fill as the MM manager’s move/fill backend, with a hardware-limited max transfer size of `0x3fffe0`.
- Lifecycle/integration role: `early_init` selects instance count, loads microcode, and installs ring/VM/IRQ ops; `sw_init` registers trap and illegal-instruction IRQs and creates rings; `hw_init` applies golden registers and starts engines; `hw_fini/suspend/resume` toggle context switch and engine halt state; idle/soft-reset hooks integrate with the common IP block framework.
- Dependencies: heavy use of amdgpu core helpers (`amdgpu_ucode_request`, `amdgpu_ring_init`, `amdgpu_ib_schedule`, `amdgpu_irq_add_id`, `amdgpu_gmc_emit_flush_gpu_tlb`), plus VI register headers and SDMA packet macros from `tonga_sdma_pkt_open.h`.
- Risks: compute/RLC paths are mostly placeholders (`sdma_v3_0_rlc_stop`, `sdma_v3_0_rlc_resume` are TODOs), several BE comments indicate unverified endian handling, unsupported ASICs hit `BUG()`, and microcode file naming is string-coupled to `asic_type`.
- Study notes: compare v3 packet length conventions with v4; note that VM flush explicitly polls invalidate completion here, unlike newer versions; observe how SRBM-based soft reset only restarts gfx rings, not compute queues.
