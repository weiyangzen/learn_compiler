# Research: sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-gadget.c

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-gadget.c`
- Purpose: main Cadence USBHS gadget/data-plane implementation: endpoint ring allocation, TRB preparation, DMA interrupt handling, stall/dequeue logic, endpoint matching/configuration, gadget lifecycle, and runtime PM integration.
- Important symbols: ring helpers `cdns2_alloc_tr_segment`, `cdns2_prepare_ring`, `cdns2_ep_tx_bulk`, `cdns2_ep_tx_isoc`, `cdns2_ep_run_transfer`, `cdns2_transfer_completed`; workaround helpers `cdns2_wa1_*`; endpoint ops `cdns2_gadget_ep_*`; IRQ flow `cdns2_usb_irq_handler`, `cdns2_thread_irq_handler`; gadget lifetime `cdns2_gadget_init/start/remove/suspend/resume`.
- Dependencies: DMA pools, runtime PM, threaded IRQs, property APIs, TRB/register macros from `cdns2-gadget.h`, and ep0 logic from `cdns2-ep0.c`.
- Integration role: this is the non-ep0 core of the Cadence driver. It owns endpoint objects, on-chip buffer allocation, request mapping, TRB submission, interrupt-driven completions, stall/wedge behavior, and UDC registration.
- Risks: the “Work around 1” stale-address bug materially shapes ring handling; ISO transfer logic is more complex than bulk due to split/TRB sizing and skip/TRBERR recovery; dequeue mutates in-flight TRBs into LINK TRBs; many paths rely on precise cycle-bit and doorbell ordering with memory barriers.
- Study notes: understand three layers in order: endpoint discovery/matching, TRB-ring production/consumption, then threaded interrupt handling. The comments around WA1 and isochronous special cases are essential for reasoning about correctness.
