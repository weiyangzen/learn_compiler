# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_cmdq_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_cmdq_regs.h`
Register definitions for `TPC7_CMDQ`, with the now-familiar CMDQ layout: global control, completion queue pointers/status/rate limits, CP message bases, LDMA/fence state, and CQ debug buffer. It is the command-queue MMIO interface for TPC7. Risks/study notes: only CQ-related queue state is present here, so queue submission studies need this file plus `tpc7_qm_regs.h`.
