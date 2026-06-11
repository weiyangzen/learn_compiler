# Research: sources/bpf-next/drivers/mfd/omap-usb.h

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/omap-usb.h`
- Purpose: tiny private header exposing the TLL helper API to the OMAP USB host core.
- Important symbols/config: declarations for `omap_tll_init()`, `omap_tll_enable()`, and `omap_tll_disable()`.
- Dependencies: expects `struct usbhs_omap_platform_data` from `<linux/platform_data/usb-omap.h>`.
- Integration role: forms the only visible contract between `omap-usb-host.c` and `omap-usb-tll.c`.
- Risks: no local documentation on call ordering or PM expectations; those semantics live in the `.c` files.
- Study notes: this is a narrow ABI surface inside the driver directory rather than a public subsystem header.
