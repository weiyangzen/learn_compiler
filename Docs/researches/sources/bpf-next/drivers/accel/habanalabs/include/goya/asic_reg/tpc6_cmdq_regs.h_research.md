# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_cmdq_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_cmdq_regs.h`
`TPC6_CMDQ` supplies command-queue register offsets for TPC6, centered on global command-queue control, CQ configuration/state, CP message and LDMA offsets, fence/status registers, and CQ buffer peek support. It fits between higher-level scheduling logic and raw MMIO operations. Risks/study notes: this header has no producer-queue definitions, so it should be paired with the corresponding QM header when studying full submission flow.
