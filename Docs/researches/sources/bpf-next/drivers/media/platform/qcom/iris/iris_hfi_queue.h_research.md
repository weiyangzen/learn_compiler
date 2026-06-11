# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_queue.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_queue.h`
- Purpose: shared-queue constants, memory-layout documentation, queue header/table structs, and queue API declarations.
- Important symbols/config: fixed sizing constants (`IFACEQ_MAX_PKT_SIZE`, `IFACEQ_QUEUE_SIZE`, `SFR_SIZE`), queue IDs, `struct iris_hfi_queue_header`, `struct iris_hfi_queue_table_header`, `struct iris_iface_q_info`.
- Dependencies/integration: consumed by core, queue, and HFI layers; comments explain the firmware-visible memory map.
- Risks/study notes: `IFACEQ_QUEUE_SIZE` assumes worst-case packeting across 64 buffers and 16 sessions; any firmware expectation mismatch here would break queue interoperability.
