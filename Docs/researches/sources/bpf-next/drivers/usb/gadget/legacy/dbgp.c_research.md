# Research: sources/bpf-next/drivers/usb/gadget/legacy/dbgp.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/dbgp.c`
- Purpose: implements an EHCI debug-port gadget directly on the gadget API, optionally printing received traffic to the kernel log or exposing it through gserial.
- Important symbols: `dbgp_setup()` handles only `GET_DESCRIPTOR` and `SET_FEATURE(USB_DEVICE_DEBUG_MODE)`; endpoint config via `dbgp_configure_endpoints()`; print mode uses `dbgp_enable_ep()`/`dbgp_complete()`.
- Dependencies/integration: bypasses composite/function frameworks and registers a raw `usb_gadget_driver`; optional serial mode uses `gserial`.
- Risks: very specialized control-path-only implementation; global singleton `dbgp` state prevents multiple instances; setup handler mutates the supposedly const control request length in-place for oversized IN requests.
- Study notes: useful as a contrast to the composite drivers: this is direct gadget-driver style, not configfs or composite-function assembly.
