# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_qm_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_qm_regs.h`
Auto-generated queue-manager offsets for `TPC4_QM`, structurally matching `TPC3_QM`: global config/status, producer/completion queue registers, CP/LDMA/fence state, and PQ/CQ debug buffers. Integration role is per-TPC submission/completion control for TPC4, with the file serving as a hardware ABI fragment consumed by low-level driver logic. Risks/study notes: per-instance files differ mainly by base address, so accidental cross-include would silently target the wrong hardware block.
