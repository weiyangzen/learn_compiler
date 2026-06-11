# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c`
- Purpose: version-specific `amdgpu_nbio_funcs`/RAS backend for NBIF v6.3.1, handling HDP remap, rev/mem queries, doorbell routing, IH setup, ASPM, and MMIO remap policy.
- Important symbols: `nbif_v6_3_1_funcs`, `nbif_v6_3_1_hdp_flush_reg`, `nbif_v6_3_1_ras`; special-case register aliases for `IP_VERSION(7, 11, 4)`; doorbell helpers for SDMA/VCN/GC/IH; `program_aspm()` and `program_ltr()`; RAS IRQ plumbing via `NBIF_7_4__SRCID__ERREVENT_ATHUB_INTERRUPT`.
- Dependencies/integration: depends on `amdgpu.h`, `soc15` register macros, generated `nbif/pcie` offset+mask headers, KFD MMIO remap constants, PCIe capability helpers, and `amdgpu_irq_add_id`/`amdgpu_ras_global_ras_isr`; it is selected by higher-level ASIC init code through `adev->nbio.funcs`.
- Risks/study notes: clock-gating/light-sleep state functions are empty stubs; many hard-coded doorbell values/AWIDs are hardware-contract sensitive; behavior branches on exact IP version and different register banks, so register/header mismatches would be easy regressions.
