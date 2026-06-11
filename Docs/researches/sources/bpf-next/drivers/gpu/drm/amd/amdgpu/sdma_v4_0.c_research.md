# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c

Source group: `group-001356-28b656a820f0`
Grouped report: `Docs/researches/groups/group-001356-28b656a820f0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c`
- Purpose: SDMA v4.x implementation for SOC15-era GPUs/APUs (Vega, Raven/Picasso/Renoir, Arcturus, Aldebaran). It extends v3 with 64-bit ring pointers, optional page queues, broader IRQ coverage, RAS support, IP-state dumping, and more IP-version-specific bring-up logic.
- Important symbols/config: `sdma_reg_list_4_0[]` defines registers captured for IP dumps; `golden_settings_*` tables are keyed by exact `IP_VERSION`; `WREG32_SDMA/RREG32_SDMA` route instance-relative MMIO; `sdma_v4_0_ip_funcs` and `sdma_v4_0_ip_block` publish the implementation.
- Ring model: separate gfx and optional page rings per instance, 64-bit doorbell-backed wptr/rptr, alignment mask `0xff`, and page-ring-specific funcs in `sdma_v4_0_page_ring_funcs`. `sdma_v4_0_fw_support_paging_queue()` gates page-queue exposure by firmware version and IP version.
- Firmware/load path: `sdma_v4_0_init_microcode()` uses shared firmware memory for Arcturus/Aldebaran but per-instance firmware otherwise; `sdma_v4_0_start()` skips manual load when firmware comes through PSP, and toggles halt/context-switch differently for SR-IOV VFs.
- IRQ/RAS/debug integration: trap/ECC/VM-hole/doorbell-invalid/poll-timeout/SRBM-write IRQs are registered per instance; `sdma_v4_0_set_ras_funcs()` chooses between built-in v4.0 RAS and external `sdma_v4_4_ras`; IP dump support snapshots `sdma_reg_list_4_0[]` into `adev->sdma.ip_dump`.
- Power/clock features: `sdma_v4_0_setup_ulv()` tweaks ULV only for specific device IDs; `sdma_v4_1_*power_gating` handles SDMA 4.1 PG; medium-grain clock gating and light sleep are driver-controlled via `cg_flags`.
- Dependencies: SOC15 register abstractions, NBIO HDP flush callbacks, PSP firmware loading policy, amdgpu RAS helpers, and packet macros from `vega10_sdma_pkt_open.h`.
- Risks: `sdma_v4_0_rlc_stop()` and `sdma_v4_0_soft_reset()` are TODOs; page queue is explicitly disabled for some SR-IOV cases; light-sleep update loops over instances but reads/writes instance `0` only, so per-instance intent is not reflected in the code; ring-id meanings for trap IRQs vary by IP version and need careful tracing.
- Study notes: packet count semantics changed from v3 (`byte_count - 1`, `ndw - 1`, `count - 1`); newer VM flush relies on `amdgpu_gmc_emit_flush_gpu_tlb()` without the extra explicit poll used in v3.
