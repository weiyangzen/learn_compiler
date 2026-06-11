# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_qm_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_qm_regs.h`
Per-instance queue manager map for `TPC5_QM`, including PQ/CQ configuration, push/status/rate-limiting, CP message and fence plumbing, and buffer debug accessors. Its integration role is identical to other `TPCx_QM` headers but with TPC5-specific base addresses. Risks/study notes: because PQ and CQ fields are nearly identical across blocks, code review should watch for copy/paste use of the wrong header constant set.
