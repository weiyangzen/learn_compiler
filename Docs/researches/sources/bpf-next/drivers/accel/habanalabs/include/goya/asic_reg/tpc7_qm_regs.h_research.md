# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_qm_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_qm_regs.h`
`TPC7_QM` is the queue-manager register map for TPC7, defining global state, producer/completion queues, CP message/LDMA/fence registers, and debug buffers. It integrates with TPC7 command submission and completion handling and likely aligns with `GOYA_ASYNC_EVENT_ID_TPC7_QM`. Risks/study notes: as with other QM headers, there is no semantic documentation of individual bitfields; names and address grouping are the only visible guides.
