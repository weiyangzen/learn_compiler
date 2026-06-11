# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.c

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.c`
- Purpose: NBIO v7.4 backend with extensive Arcturus/Aldebaran special-casing, doorbells for many SDMA instances, ASPM/LTR, BACO fixup, and the richest visible NBIO RAS implementation in this subset.
- Important symbols: `nbio_v7_4_funcs`, `nbio_v7_4_hdp_flush_reg`, `nbio_v7_4_ras`, `nbio_v7_4_ras_hw_ops`; key RAS helpers include `query_ras_error_count()`, no-BIFring interrupt handlers, IRQ registration for controller and ATHUB error events, and `enable_doorbell_interrupt()`.
- Dependencies/integration: depends on `amdgpu_ras.h`, generated NBIO headers, `irqsrcs_nbif_7_4.h`, sideband `smn*` register access, and global RAS infrastructure (`amdgpu_ras_find_obj`, `amdgpu_ras_global_ras_isr`, `amdgpu_nbio_ras_late_init`).
- Risks/study notes: medium-grain clock gating is a TODO stub; many Aldebaran-only local register aliases compensate for incomplete headers; SDMA register spacing is irregular and encoded manually, making this file especially sensitive to copy/paste errors.
