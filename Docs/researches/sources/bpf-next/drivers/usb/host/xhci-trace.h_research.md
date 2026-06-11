# Research: sources/bpf-next/drivers/usb/host/xhci-trace.h

Source group: `group-003440-11ca9da712e3`
Grouped report: `Docs/researches/groups/group-003440-11ca9da712e3_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-trace.h`
Purpose: defines the xHCI tracepoint schema used for runtime instrumentation of controller state, TRBs, devices, URBs, rings, ports, doorbells, and debug-cap requests.

- Structure: uses `TRACE_SYSTEM xhci-hcd` and `TRACE_SYSTEM_VAR xhci_hcd`; declares reusable `DECLARE_EVENT_CLASS(...)` templates and many `DEFINE_EVENT(...)` instances. Trace generation is finalized with `TRACE_INCLUDE_PATH .`, `TRACE_INCLUDE_FILE xhci-trace`, and `<trace/define_trace.h>`.
- Important event classes: `xhci_log_msg` for formatted debug strings; `xhci_log_ctx`, `xhci_log_ep_ctx`, `xhci_log_slot_ctx`, and `xhci_log_ctrl_ctx` for container/input/slot/endpoint context snapshots; `xhci_log_trb` for raw TRB fields with decode helpers; `xhci_log_urb` for URB enqueue/dequeue/giveback state; `xhci_log_ring` and `xhci_log_portsc` for ring/port status; `xhci_log_doorbell` for bell writes; `xhci_dbc_log_request` for debug capability requests.
- Dependencies: includes `xhci.h` and `xhci-dbgcap.h`, and relies on many xHCI helper decoders such as `xhci_decode_trb()`, `xhci_decode_ep_context()`, `xhci_decode_slot_context()`, `xhci_decode_ctrl_ctx()`, `xhci_decode_portsc()`, `xhci_decode_doorbell()`, plus ring translation helpers like `xhci_trb_virt_to_dma()`.
- Integration role: provides structured observability for the xHCI host stack and debug capability paths; trace consumers can correlate command/event ring activity, device context transitions, URB lifecycle, and port/link state without adding ad hoc logging.
- Risks/study notes: tracepoint field layouts become a de facto observability ABI for tooling. Several events dereference deep structure fields (`urb->ep`, `vdev->udev`, ring segments), so callers must only emit them with valid/live objects. Decode helpers and `__get_buf(XHCI_MSG_MAX)` keep output human-readable, making this header a useful map of the driver’s operational state model.
