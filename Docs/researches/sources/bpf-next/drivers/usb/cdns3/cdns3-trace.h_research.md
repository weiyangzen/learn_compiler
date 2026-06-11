# Research: sources/bpf-next/drivers/usb/cdns3/cdns3-trace.h

Source group: `group-003399-aed1088a57a0`
Grouped report: `Docs/researches/groups/group-003399-aed1088a57a0_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdns3-trace.h`
- Purpose: tracepoint definition header for the older `cdns3` USB gadget/device controller path. It builds a rich ftrace surface for endpoint state, TRBs, rings, control requests, IRQ decoding, and request lifecycle.
- Important symbols/config: `TRACE_SYSTEM cdns3`, `CDNS3_MSG_MAX`, many `TRACE_EVENT`/`DECLARE_EVENT_CLASS`/`DEFINE_EVENT` blocks. Reused event classes cover doorbells, USB IRQs, EP IRQs, control requests, request objects, aligned buffers, TRBs, ring dumps, endpoint state, and request-handled accounting.
- Dependencies: Linux trace infrastructure (`linux/tracepoint.h`, `trace/define_trace.h`), USB request/control helpers (`linux/usb/ch9.h`, `usb_decode_ctrl()`), local Cadence helpers from `core.h`, `cdns3-gadget.h`, `cdns3-debug.h`, and MMIO reads via `readl()`.
- Integration role: consumed by runtime `trace_cdns3_*` calls elsewhere; the `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` tail is required so the trace generator can instantiate definitions correctly.
- Risks: debug formatting reads live registers in trace fast paths, exposes request/TRB pointers in logs, and depends on fixed-size decode buffers. `__get_buf(CDNS3_MSG_MAX)` consumers rely on helper decoders not overrunning/truncating unexpectedly.
- Study notes: the event taxonomy mirrors the controller model well. For behavior tracing, the most useful anchors are `cdns3_ctrl_req`, `cdns3_ep_queue`/`giveback`, `cdns3_prepare_trb`/`complete_trb`, `cdns3_ring`, and IRQ decode events.
