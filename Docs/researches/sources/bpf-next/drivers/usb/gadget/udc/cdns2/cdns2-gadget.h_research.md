# Research: sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-gadget.h

Source group: `group-003424-2f4d927ac952`
Grouped report: `Docs/researches/groups/group-003424-2f4d927ac952_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-gadget.h`
- Purpose: internal hardware/driver contract for the Cadence USBHS gadget driver. It defines MMIO register layouts, ADMA/TRB formats, endpoint/request/device state, and the internal function prototypes used by the implementation.
- Important symbols: `struct cdns2_ep0_regs`, `cdns2_epx_regs`, `cdns2_interrupt_regs`, `cdns2_usb_regs`, `cdns2_adma_regs`; TRB constants like `TRBS_PER_SEGMENT`, `TRB_NORMAL`, `TRB_LINK`, `TRB_CYCLE`; endpoint state bits like `EP_ENABLED`, `EP_STALLED`, `EP_RING_FULL`; core runtime structs `cdns2_ring`, `cdns2_endpoint`, `cdns2_request`, `cdns2_device`.
- Dependencies: Linux gadget core types (`usb_ep`, `usb_request`, `usb_gadget`), DMA types, workqueues, list management, and little-endian MMIO fields. The header assumes callers use proper `readb/readw/readl` style access around these packed register structs.
- Integration role: shared backbone for the Cadence driver family. `cdns2-pci.c` seeds a `cdns2_device`, tracepoints inspect these structs, and the unseen gadget implementation must honor the TRB ring model, endpoint selection, and EP0 state machine declared here.
- Risks: the packed register layouts are ABI-critical; any offset mistake breaks hardware access. TRB buffering has strict 4 KB boundary rules. `eps_supported` encoding and `CDNS2_IF_EP_EXIST()` are subtle and worth tracing carefully before modifying endpoint-discovery logic. The presence of WA1 workaround fields shows controller-specific corner cases exist outside the generic ring model.
- Study notes: start from `cdns2_device`, then follow `cdns2_endpoint` ring ownership fields (`pcs`, `ccs`, `enqueue`, `dequeue`) and EP0 stages (`CDNS2_SETUP_STAGE`..`STATUS_STAGE`) into the implementation.
