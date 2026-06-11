# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_1_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_1_regs.h`
Register offsets for DMA queue manager 1. It matches the same `QMAN` layout as QM0, rebased to the `0x408000` region.

Important symbols mirror QM0 exactly: `GLBL_*`, `PQ_*`, `CQ_*`, `CP_*`, and queue buffer debug registers. Dependencies are on shared naming conventions rather than includes; this file is aggregated by `goya_regs.h`, and the absolute block base is also listed in `goya_blocks.h`. Risks: there is no dedicated mask header shown for QM1, so software likely reuses QM0 field definitions where layouts match; that is efficient but creates silent breakage risk if hardware revisions ever diverge. Study note: treat this as a pure address rebasing of QM0 unless other source proves otherwise.
