# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_qm_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_qm_regs.h`
Queue-manager offset map for `TPC6_QM`; symbols cover global config/error reporting, producer/completion queues, CP and fence machinery, and debug buffers. It integrates as the per-engine queue-management address space for TPC6. Risks/study notes: the file is structurally identical to other TPC QM headers except for base addresses, so diffs across instances are mainly useful for spotting address windows, not behavior changes.
