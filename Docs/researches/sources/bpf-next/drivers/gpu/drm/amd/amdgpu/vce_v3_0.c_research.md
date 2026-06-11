# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v3_0.c

Source group: `group-001362-962fb1c9343d`
Grouped report: `Docs/researches/groups/group-001362-962fb1c9343d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vce_v3_0.c`
- VCE 3.x backend adds harvested dual-instance hardware support, up to three rings (firmware-gated by `FW_52_8_3`), GRBM instance multiplexing around MMIO access, and VM-mode submission on newer ASICs with `VCE_CMD_IB_VM`/TLB flush/pipeline sync helpers.
- Integrates with `amdgpu_vce_*`, legacy VCE trap IRQ, SMU harvest fuses, and clock/power gating helpers that must run per visible instance; `sw_init` sizes memory for both instances, may reduce ring count to 2 based on firmware, and `set_ring_funcs` picks physical vs VM rings from ASIC type.
- Risks/study notes: global `GRBM_GFX_INDEX` switching guarded by `grbm_idx_mutex` is easy to misuse, busy detection/soft reset depend on vendor-specific status interpretation, and harvest plus firmware-version branching materially changes the exposed execution model.
