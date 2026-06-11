# Research: sources/bpf-next/drivers/usb/gadget/function/uvc_trace.h

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/uvc_trace.h`
- Purpose: declares tracepoints for UVC gadget USB request lifecycle events.
- Important symbols: `TRACE_SYSTEM uvcg`; event class `uvcg_video_req`; concrete events `uvcg_video_complete` and `uvcg_video_queue`.
- Dependencies/integration: depends on tracepoint infrastructure and `struct usb_request`; included from `uvc_video.c` for runtime tracing of request queue depth.
- Risks: trace payload is intentionally minimal (`req`, `length`, `queued`), so it will not explain higher-level buffer state on its own.
- Study notes: the header uses the standard Linux trace include footer with `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE`.
