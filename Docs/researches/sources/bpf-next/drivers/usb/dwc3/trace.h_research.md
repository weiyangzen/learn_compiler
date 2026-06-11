# Research: sources/bpf-next/drivers/usb/dwc3/trace.h

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/dwc3/trace.h`
- Purpose: defines ftrace tracepoints for DWC3 mode changes, MMIO, events, control requests, USB requests, gadget commands, TRBs, and endpoint state.
- Important symbols/configuration: event classes `dwc3_log_set_prtcap`, `dwc3_log_io`, `dwc3_log_event`, `dwc3_log_ctrl`, `dwc3_log_request`, `dwc3_log_generic_cmd`, `dwc3_log_gadget_ep_cmd`, `dwc3_log_trb`, `dwc3_log_ep`; concrete events like `dwc3_readl`, `dwc3_prepare_trb`, `dwc3_gadget_ep_enable`, etc.
- Dependencies: tracepoint infrastructure, `core.h`, `debug.h`, stringifier helpers such as `dwc3_decode_event()` and `dwc3_trb_type_string()`.
- Integration role: gives high-value observability for the paths in `gadget.c` and core mode switches, especially for timing/race debugging.
- Risks: trace formatting dereferences dynamic state such as endpoint descriptors and request pointers; it assumes the traced objects remain valid at trace call time.
- Study notes: the trace fields mirror the driver’s mental model. Reading the trace classes is a good shortcut to understanding which state transitions the author considered operationally important.
