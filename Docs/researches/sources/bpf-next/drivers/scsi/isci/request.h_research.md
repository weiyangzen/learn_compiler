# Research: sources/bpf-next/drivers/scsi/isci/request.h

Source group: `group-003215-9da22c39090b`
Grouped report: `Docs/researches/groups/group-003215-9da22c39090b_research.md`

## `sources/bpf-next/drivers/scsi/isci/request.h`
- Purpose: defines the request object, STP/PIO helper state, request-state enum, and public request-management APIs.
- Important symbols: `struct isci_request` embeds protocol payload buffers, a hardware task-context pointer, inline SGL storage, completion/status fields, and state flags such as `IREQ_PENDING_ABORT`, `IREQ_ABORT_PATH_ACTIVE`, and `IREQ_NO_AUTO_FREE_TAG`; `REQUEST_STATES` enumerates the request state machine.
- Dependencies: includes `isci.h`, `host.h`, and `scu_task_context.h`; uses libsas task and TMF types through the tagged union.
- Integration role: shared contract between request execution logic and the rest of the driver. The memory layout matters because `sci_io_request_get_dma_addr()` computes device DMA addresses by offsetting within the `isci_request` object.
- Risks: `sci_io_request_get_dma_addr()` assumes the requested subobject lives entirely inside `struct isci_request`; layout changes can silently break DMA-address derivation. `saved_rx_frame_index` comment says “non-NULL,” but the field is an integer index with `SCU_INVALID_FRAME_INDEX` sentinel semantics.
- Study notes: the inline SGL scheme is split between the first two pairs living inside `struct scu_task_context` and overflow pairs in `sg_table[]`; helper functions in `request.c` abstract that detail.
