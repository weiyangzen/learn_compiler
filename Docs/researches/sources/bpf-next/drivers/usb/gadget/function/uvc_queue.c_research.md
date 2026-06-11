# Research: sources/bpf-next/drivers/usb/gadget/function/uvc_queue.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/uvc_queue.c`
- Purpose: wraps videobuf2 for the UVC gadget’s video-output queue, handling buffer setup, queuing, dequeueing, mmap, cancellation, and streaming enable/disable.
- Important symbols: `uvc_queue_setup()`, `uvc_buffer_prepare()`, `uvc_buffer_queue()`, `uvcg_queue_enable()`, `uvcg_queue_cancel()`, `uvcg_complete_buffer()`; `queue->use_sg` selects DMA-SG vs vmalloc backing.
- Dependencies/integration: depends on VB2 (`videobuf2-dma-sg`, `videobuf2-vmalloc`) and feeds buffers to `uvc_video.c` through `irqqueue`; uses `uvc_video` fields like `imagesize`, `reqs_per_frame`, `req_size`, `max_req_size`.
- Risks: queue state is split between VB2’s mutex-protected API and the driver’s IRQ spinlock path; disconnect handling relies on the `UVC_QUEUE_DISCONNECTED` flag to avoid races with QBUF/DQBUF; the non-SG fallback in `uvcg_alloc_buffers()` changes memory ops after an allocation failure.
- Study notes: capture vs output semantics differ in `uvc_buffer_prepare()`; for output, `req_payload_size` precomputes isoch packet payload sizing including UVC request headers.
