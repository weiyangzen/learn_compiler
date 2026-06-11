# Research: sources/bpf-next/include/linux/usb/hcd.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/hcd.h`
- Purpose: main internal header for USB host controller drivers; defines `usb_hcd`, `hc_driver`, HCD lifecycle, URB submission/giveback, root-hub support, bandwidth accounting, and usbmon hooks.
- Important symbols: `struct usb_hcd`, `struct hc_driver`, `struct giveback_urb_bh`, HCD flag/state macros, PID constants, TT structures, hub-class request encodings, bus-time macros, and exported helpers like `usb_add_hcd()`, `usb_hcd_submit_urb()`, `usb_hcd_map_urb_for_dma()`.
- Dependencies/integration: tightly coupled to usbcore internals, PM, PCI/platform glue, DMA pools, root-hub emulation, and usbmon; HCD drivers populate `hc_driver` and store private state in `hcd_priv[]`.
- Risks/study notes: the API mixes host lifecycle, DMA, PM, and bandwidth scheduling, so callback ordering matters; many flags are atomic-bit managed, some interfaces are optional per controller generation, and fallback stubs under config guards can silently disable functionality.
