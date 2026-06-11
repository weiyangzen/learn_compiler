# Research: sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-trace.h

Source group: `group-003424-2f4d927ac952`
Grouped report: `Docs/researches/groups/group-003424-2f4d927ac952_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-trace.h`
- Purpose: ftrace/tracepoint definitions for Cadence gadget events, covering control flow, IRQs, requests, TRBs, ring dumps, and endpoint configuration.
- Important symbols: event classes `cdns2_log_enable_disable`, `cdns2_log_simple`, `cdns2_log_doorbell`, `cdns2_log_usb_irq`, `cdns2_log_request`, `cdns2_log_trb`, `cdns2_log_ring`, `cdns2_log_ep`; concrete events such as `cdns2_pullup`, `cdns2_ep0_irq`, `cdns2_request_enqueue`, `cdns2_queue_trb`, `cdns2_ring`, `cdns2_epx_hw_cfg`.
- Dependencies: Linux tracepoint macros, USB descriptor helpers, `cdns2-gadget.h`, and string-decoder helpers from `cdns2-debug.h`. Some events read live MMIO registers with `readl/readw/readb` during `TP_fast_assign`.
- Integration role: observability layer for the Cadence driver. It exposes enough state to reconstruct EP0 control sequencing, DMA doorbells, per-request TRB placement, and endpoint register programming.
- Risks: some events are expensive. `cdns2_ring` copies the full endpoint struct plus an entire TRB segment into dynamic trace buffers. Several events dereference endpoint descriptors or read hardware registers at trace time, so invalid lifetimes or racing state can distort output. Trace callers need valid `pep->endpoint.desc` for `usb_endpoint_type()`.
- Study notes: use these definitions as a map of the driver’s important transitions. The event names effectively document the internal workflow even without the rest of the implementation.
