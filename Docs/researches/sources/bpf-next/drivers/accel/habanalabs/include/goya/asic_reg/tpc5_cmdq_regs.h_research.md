# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_cmdq_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_cmdq_regs.h`
Auto-generated `TPC5_CMDQ` register offsets for global command-queue state, CQ programming/status, CP message bases, LDMA commit parameters, fence counters/data, and debug buffer reads. This is part of the per-engine queue execution path and likely works with `goya_async_events.h` IDs for TPC5 CMDQ/QM events. Risks/study notes: the header is minimal but ABI-sensitive; all semantics are in naming and address layout.
