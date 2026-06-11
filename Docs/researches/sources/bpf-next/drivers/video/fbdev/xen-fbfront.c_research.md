# Research: sources/bpf-next/drivers/video/fbdev/xen-fbfront.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/fbdev/xen-fbfront.c`
- Purpose: Xen PV framebuffer frontend driver using XenBus and a shared page/ring protocol to expose a guest-side framebuffer.
- Important symbols/config: `struct xenfb_info` tracks guest framebuffer memory, dirty rectangle, resize state, shared page, GFN arrays, IRQ, and XenBus device; module param array `video[] = {mem_mb, width, height}`.
- Dependencies: XenBus state machine, event channels/IRQs, `xen/interface/io/fbif.h` ring layout, deferred fb I/O (`fb_deferred_io`), and VM memory-to-GFN conversion.
- Integration role: allocates a vmalloc framebuffer, exports its page list through a shared page, connects to the backend via XenStore keys (`page-ref`, `event-channel`, `protocol`, `feature-update`), and pushes dirty rectangles/resizes as ring events.
- Risks: no grant-table support yet; resize is bounded by initial width/height and buffer size; update transmission can stall behind a full ring and relies on dirty-rectangle coalescing; event handler ignores inbound semantics except advancing producer/consumer.
- Study notes: `xenfb_refresh()` is the main update coalescer; `xenfb_set_par()` only queues a resize event, while actual memory layout stays fixed; deferred I/O is the mechanism that turns page writes into display updates.
