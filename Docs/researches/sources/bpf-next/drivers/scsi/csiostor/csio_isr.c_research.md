# Research: sources/bpf-next/drivers/scsi/csiostor/csio_isr.c

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_isr.c`
- Purpose: interrupt handling for non-data events, firmware event queues, SCSI completions, and legacy INTx/MSI multiplexing, plus MSI-X allocation/description logic.
- Important symbols/logic: `csio_nondata_isr()`, `csio_fwevt_handler()`, `csio_process_scsi_cmpl()`, `csio_scsi_isr_handler()`, `csio_fcoe_isr()` for shared INTx/MSI mode, `csio_request_irqs()`, `csio_enable_msix()`, `csio_intr_enable()/disable()`, and queue-set reduction via `csio_reduce_sqsets()`.
- Dependencies: queue processing (`csio_wr_process_iq`, `csio_get_q`), mailbox ISR handling, hardware slow interrupt handling, SCSI completion helpers, Linux IRQ and PCI vector APIs.
- Integration role: maps hardware queue completions and firmware/mailbox events into deferred work (`evtq_work`), SCSI midlayer callbacks, and mailbox completion flow. It also decides interrupt mode at runtime based on `csio_msi`, firmware queue limits, and vector availability.
- Risks: concurrency is dense here. The `CSIO_HWF_FWEVT_PENDING` flag gates worker scheduling and must stay coherent with event-queue processing. Shared INTx mode multiplexes slow interrupts, forward ingress processing, and mailbox handling in one ISR. Queue-set reduction changes CPU/vector topology dynamically.
- Study notes: first separate the three interrupt classes: non-data/mailbox, firmware event queue, and SCSI IQs. Then follow how MSI-X vs MSI/INTx changes ownership of those paths.
