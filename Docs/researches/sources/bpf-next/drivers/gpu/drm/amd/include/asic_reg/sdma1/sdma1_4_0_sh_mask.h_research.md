# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_sh_mask.h

Source group: `group-001532-3ab43fbb3f1c`
Grouped report: `Docs/researches/groups/group-001532-3ab43fbb3f1c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_0_sh_mask.h`
- Purpose: defines per-register field layout for SDMA1 v4.0 using `__SHIFT` and `_MASK` macros. This is the semantic companion to the offset file.
- Important symbols/configuration: it covers virtualization and VM controls (`VM_CNTL`, `ACTIVE_FCN_ID`, `VF_ENABLE`, `VIRT_RESET_REQ`), power/clock gating (`POWER_CNTL`, `CLK_CTRL`, `ULV_CNTL`), UTCL1 translation/cache/invalidation state, error/EDC/perf counters, and the queue-control/status fields repeated for `GFX`, `PAGE`, `RLC0`, and `RLC1`.
- Particularly useful fields: `SDMA1_CNTL__*` exposes trap, sem-wait interrupt, preemption, and auto-context-switch bits; `SDMA1_STATUS_REG__*` and `SDMA1_STATUS1_REG__*` expose detailed engine-idle/backpressure state; `SDMA1_*_RB_CNTL__*` and `SDMA1_*_IB_CNTL__*` define the core ring and indirect-buffer programming model.
- Dependencies/integration role: consumers combine these masks with the offset constants to encode register writes and decode status/debug state. The `CONTEXT_REG_TYPE*` and `PUB_REG_TYPE*` bitmaps also describe register-class groupings that likely matter for save/restore or virtualization logic.
- Risks: there are many reserved bits and mechanically repeated fields; incorrect shift/mask use can write undefined bits or misdecode status. Several address fields are aligned (`SHIFT` > 0 with low bits masked off), so raw addresses must be pre-aligned.
- Study notes: the queue register schemas are almost structurally identical across `GFX`, `PAGE`, `RLC0`, and `RLC1`; once one family is understood, the others mostly follow by substitution.
