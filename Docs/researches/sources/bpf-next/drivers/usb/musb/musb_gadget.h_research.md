# Research: sources/bpf-next/drivers/usb/musb/musb_gadget.h

Source group: `group-003447-8ba81bf3327d`
Grouped report: `Docs/researches/groups/group-003447-8ba81bf3327d_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_gadget.h`
- Purpose: gadget-side public header defining request/endpoint wrappers and compile-time stubs when gadget support is disabled.
- Important symbols: `enum buffer_map_state`; `struct musb_request` extends `usb_request` with queue/DMA bookkeeping; `struct musb_ep` wraps `usb_ep` with hardware binding, request queue, stall/wedge state, and DMA channel; `next_request()` gets queue head.
- Dependencies: Linux list API, gadget core types, `struct musb` / `struct musb_hw_ep` from core headers.
- Integration role: shared contract between `musb_gadget.c`, `musb_gadget_ep0.c`, and the rest of the driver; exposes `musb_g_giveback()`, `musb_ep_restart()`, request alloc/free, and endpoint-0 ops.
- Risks: many fields are stateful and modified under the controller lock; misuse of `busy`, `wedged`, or `map_state` would break queue ordering or DMA cleanup.
- Study notes: this header is the fastest way to understand the gadget-side object model before reading the implementation files.
