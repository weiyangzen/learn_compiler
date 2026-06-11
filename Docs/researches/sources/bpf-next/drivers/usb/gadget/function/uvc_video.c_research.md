# Research: sources/bpf-next/drivers/usb/gadget/function/uvc_video.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/uvc_video.c`
- Purpose: handles USB-side streaming for the UVC gadget: packet/header encoding, request allocation, request completion, worker-driven pump/submission, and stream enable/disable.
- Important symbols: encoders `uvc_video_encode_bulk()`, `uvc_video_encode_isoc()`, `uvc_video_encode_isoc_sg()`; request lifecycle helpers `uvcg_video_usb_req_queue()`, `uvc_video_complete()`, `uvc_video_alloc_requests()`; workers `uvcg_video_pump()` and `uvcg_video_hw_submit()`.
- Dependencies/integration: sits between queued V4L2 buffers (`uvc_queue`) and USB endpoint requests; uses tracepoints from `uvc_trace.h`; depends on gadget speed/endpoint type to size requests and choose bulk vs isoch transport strategy.
- Risks: concurrency is nontrivial, split across `req_lock`, queue `irqlock`, a workqueue, and a kthread worker; disable path must recover buffers still referenced by in-flight requests; isoch zero-length request behavior is deliberate and coupled to `UVCG_REQ_MAX_ZERO_COUNT`; `UVC_QUEUE_DROP_INCOMPLETE` propagates transfer errors into buffer completion.
- Study notes: bulk queues directly to the endpoint from the pump worker, while isoch fills `req_ready` and uses the completion/kthread path to keep the endpoint fed; header generation injects PTS/SCR timestamps based on VB2 timestamps and gadget frame number support.
