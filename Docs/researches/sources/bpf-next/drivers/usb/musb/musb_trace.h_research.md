# Research: sources/bpf-next/drivers/usb/musb/musb_trace.h

Source group: `group-003447-8ba81bf3327d`
Grouped report: `Docs/researches/groups/group-003447-8ba81bf3327d_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_trace.h`
- Purpose: tracepoint schema for MUSB controller logging, state transitions, register accesses, URBs, gadget requests, ISR snapshots, and optional CPPI41 DMA events.
- Important symbols: `TRACE_EVENT(musb_log)`, `musb_state`, register read/write event classes (`musb_regb/regw/regl`), `musb_isr`, URB event class (`musb_urb_*`), gadget request event class (`musb_req_*`), and conditional `musb_cppi41_*`.
- Dependencies: Linux tracepoint infrastructure, `musb_core.h`, `linux/usb.h`, optional `cppi_dma.h`.
- Integration role: instrumentation contract for the rest of the driver; `musb_trace.c` only instantiates these definitions.
- Risks: trace fields capture internal pointers and hardware addresses; format stability matters for tooling, and conditional CPPI41 events mean trace availability depends on config.
- Study notes: the trace event set mirrors the driver’s major object lifecycles; good reference for request/URB state fields considered important by maintainers.
