# Research: sources/bpf-next/drivers/usb/dwc3/core.h

Source group: `group-003410-cf2dcc4ea692`
Grouped report: `Docs/researches/groups/group-003410-cf2dcc4ea692_research.md`

## `sources/bpf-next/drivers/usb/dwc3/core.h`
- Purpose: primary hardware/software contract for the driver: register map, bitfields, controller revision IDs, event/TRB formats, controller/endpoint/request structs, helper macros, and public prototypes.
- Important symbols/config: `struct dwc3`, `struct dwc3_ep`, `struct dwc3_request`, `struct dwc3_event_buffer`, `struct dwc3_hwparams`, `union dwc3_event`; revision helpers `DWC3_VER_IS*`; mode constants like `DWC3_GCTL_PRTCAP_*`; event/TRB constants; compile-time stubs for host/gadget/DRD/ULPI depending on Kconfig.
- Dependencies: Linux USB gadget/core headers, role/OTG APIs, ULPI, PHY, power-supply, debugfs, DMA, workqueue, locking primitives.
- Integration role: shared ABI within the driver family; all `.c` files depend on these register definitions and `struct dwc3` fields, so this header effectively defines the cross-file state layout and hardware programming vocabulary.
- Risks: `struct dwc3` is very large and mixes runtime state, quirk flags, PM state, and hardware capability caches, which increases coupling; many bitfield macros are revision-specific and easy to misuse outside their valid IP/version range; some naming reflects historical behavior and quirks rather than clean abstraction.
- Study notes: start with `struct dwc3`, then the revision macros, then event/TRB structs; those three areas explain most control flow in the implementation files.
