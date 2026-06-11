# Research: sources/bpf-next/drivers/scsi/ibmvscsi/ibmvscsi.h

Source group: `group-003209-7c58dc056023`
Grouped report: `Docs/researches/groups/group-003209-7c58dc056023_research.md`

## `sources/bpf-next/drivers/scsi/ibmvscsi/ibmvscsi.h`
- Purpose: shared definitions for the initiator driver.
- Important symbols/config: queue sizing constants (`IBMVSCSI_MAX_REQUESTS_DEFAULT`, `IBMVSCSI_MAX_SECTORS_DEFAULT`, `IBMVSCSI_MAX_LUN`, `MAX_INDIRECT_BUFS`); transport containers `struct crq_queue`, `struct srp_event_struct`, `struct event_pool`; recovery enum `enum ibmvscsi_host_action`; per-adapter state in `struct ibmvscsi_host_data`.
- Dependencies: Linux completion/list/interrupt types and SRP/VIO protocol structs from `scsi/viosrp.h`.
- Integration role: the `.c` file stores all live CRQ, DMA, sent-list, timer, and MAD capability state in `ibmvscsi_host_data`; `srp_event_struct` is the central correlation object for both SCSI commands and internal MAD/login traffic.
- Risks/study notes: `atomic_t free` is the event-pool ownership guard, so pool misuse is a major failure mode; understanding `xfer_iu` versus inline `iu` is essential because requests are composed locally then copied into coherent transfer storage.
