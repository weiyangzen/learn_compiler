# Research: sources/bpf-next/drivers/usb/cdns3/cdnsp-trace.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-trace.h`
- Purpose: tracepoint definition header for the Cadence CDNSP gadget/device-side driver; it captures endpoint, request, TRB, ring, context, port, and control-request state for runtime debugging.
- Important symbols: `TRACE_SYSTEM cdnsp-dev`, `CDNSP_MSG_MAX`, many `DECLARE_EVENT_CLASS` templates (`cdnsp_log_ep`, `cdnsp_log_trb`, `cdnsp_log_request`, `cdnsp_log_ring`, etc.) and concrete `DEFINE_EVENT` instances. Custom `TRACE_EVENT`s cover TRB lookup, port capability info, and stream calculations.
- Dependencies/integration: depends on structure layouts from `cdnsp-gadget.h` and string/decoder helpers from `cdnsp-debug.h` such as `cdnsp_decode_trb()`, `cdnsp_decode_ep_context()`, `cdnsp_ring_type_string()`, and `usb_decode_ctrl()`. Included by runtime code plus `trace/define_trace.h`.
- Risks/study notes: trace assignments dereference deep nested pointers (`state->new_deq_seg`, `preq->pep`, `ring->enq_seg`) and assume valid objects at trace call sites. `CDNSP_MSG_MAX` is intentionally below trace buffer limits, but verbose decoders can still truncate messages.
