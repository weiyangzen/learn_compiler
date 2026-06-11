# Research: sources/bpf-next/drivers/infiniband/hw/irdma/i40iw_hw.h

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/i40iw_hw.h`
- Purpose: declares gen1 i40iw register addresses, field masks/shifts, device capability constants, and `i40iw_init_hw()`.
- Important symbols/configuration: PF/VF BAR offsets for CQP/CQ/AEQ/WQE registers, interrupt control registers such as `I40E_PFINT_CEQCTL(_INTPF)`, HMC invalidation registers, and gen1 limits like `I40IW_MAX_WQ_ENTRIES`, `I40IW_MAX_PDS`, `I40IW_FIRST_VF_FPM_ID`.
- Dependencies: paired directly with `i40iw_hw.c`; common code consumes the masks/shifts via the `dev->hw_masks` / `dev->hw_shifts` tables.
- Integration role: acts as the ABI-ish description layer for gen1 MMIO and queue/resource encoding.
- Risks/study notes: this file hardcodes many hardware bit positions used indirectly through generic index tables, so index ordering between arrays and `enum irdma_*` in `irdma.h` must stay synchronized.
