# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dma.c

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dma.c`
- Purpose: DMA/ring-header backend for HCI transfers and IBI handling.
- Important symbols/config: software ring sizing constants; RHS/RH register definitions; `struct hci_rh_data`, `struct hci_rings_data`; exported ops `mipi_i3c_hci_dma`.
- Core logic: `hci_dma_init()` discovers available ring headers, allocates coherent command/response/IBI status rings plus mapped IBI data buffers, registers cleanup, then enables rings via `hci_dma_init_rings()`. `hci_dma_queue_xfer()` writes descriptors and DMA addresses into ring memory and advances enqueue pointers.
- Completion/error flow: `hci_dma_xfer_done()` consumes response ring entries, unmaps DMA, verifies TID, fills `xfer->response`, and completes waiting transfers; `hci_dma_dequeue_xfer()` aborts the ring, patches queued descriptors into no-ops, restarts the ring, and is reused by `handle_error()`.
- IBI integration: request/free/recycle routines use generic IBI pools; `hci_dma_process_ibi()` reconstructs possibly wrapped IBI payloads from chunk rings and queues them into the core.
- Risks/study notes: ring memory arithmetic uses `void *` plus byte counts, a common kernel style but easy to misread; dequeue/abort recovery is intentionally blunt; code assumes one transfer ring (`ring 0`) even if more are available; IBI payload handling copies rather than zero-copy because chunk lifetime/order is not stable.
