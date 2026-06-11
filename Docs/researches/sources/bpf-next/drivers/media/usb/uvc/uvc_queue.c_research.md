# Research: sources/bpf-next/drivers/media/usb/uvc/uvc_queue.c

Source group: `group-002269-bf8817ea13d2`
Grouped report: `Docs/researches/groups/group-002269-bf8817ea13d2_research.md`

## `sources/bpf-next/drivers/media/usb/uvc/uvc_queue.c`
- Purpose: videobuf2-backed queue management for UVC video and metadata buffers, including disconnect cancellation and async buffer completion.
- Important symbols/configuration: `uvc_queue_qops` vs `uvc_meta_queue_qops`; `uvc_queue_cancel()` marks queues disconnected; `uvc_queue_next_buffer()` and `uvc_queue_buffer_release()` manage refcounted buffer lifetime; `uvc_no_drop_param` controls whether errored buffers are requeued or returned as errors.
- Dependencies: vb2/vmalloc, UVC streaming start/stop hooks, PM helpers, timestamp update helper `uvc_video_clock_update()`.
- Integration role: this is the common queue substrate used by registered video and metadata nodes. It serializes vb2 operations with a mutex and uses an IRQ-side list for buffers consumed by URB handlers.
- Risks: mixed mutex/spinlock/refcount lifetime is subtle; disconnect handling depends on `UVC_QUEUE_DISCONNECTED` being set under `irqlock`; output buffers and capture buffers have different `bytesused` semantics; requeue-on-error behavior is module-parameter dependent.
- Study notes: data-path readers should focus on `uvc_buffer_prepare()`, `uvc_buffer_queue()`, `uvc_queue_next_buffer()`, and `uvc_queue_cancel()`. This file does not decode payloads; it only manages buffer ownership and completion.
