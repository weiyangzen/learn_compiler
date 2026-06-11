# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pmmu_hbw_stlb_regs.h

Source group: `group-001005-ade6925e20c1`
Grouped report: `Docs/researches/groups/group-001005-ade6925e20c1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pmmu_hbw_stlb_regs.h`
- Auto-generated register offset list for the `PMMU_HBW_STLB` unit, defining where the STLB/MMU control registers live in MMIO space.
- The address layout mirrors the mask header: initial status and hop-base registers, invalidation and cache-control windows, threshold/interrupt control, range invalidation, then the ASID scrambler control plus a run of polynomial matrix registers.
- Integration is straightforward with `pmmu_hbw_stlb_masks.h`; together they form the full programming surface for STLB configuration and maintenance. Study note: the register order hints at operational phases: configure, invalidate/observe, then optionally harden via ASID scrambling. Risk is low-level maintenance code targeting the wrong invalidation register because several names differ only by suffix.
