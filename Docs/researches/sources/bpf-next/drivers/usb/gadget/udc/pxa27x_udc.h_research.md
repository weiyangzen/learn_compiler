# Research: sources/bpf-next/drivers/usb/gadget/udc/pxa27x_udc.h

Source group: `group-003428-dd65599b731b`
Grouped report: `Docs/researches/groups/group-003428-dd65599b731b_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/pxa27x_udc.h`
- Purpose: register definitions, endpoint-construction macros, structure layouts, and logging helpers for the PXA27x UDC driver.
- Important symbols/configuration: MMIO register offsets and masks (`UDCCR`, `UDCICR*`, `UDCISR*`, `UDCCSR*`, `UDCCONR_*`), access macros (`udc_readl`, `udc_ep_readl`, etc.), endpoint description builders (`USB_EP_*`, `PXA_EP_*`), core structs (`udc_usb_ep`, `pxa_ep`, `pxa27x_request`, `pxa_udc`), EP0 states, and endpoint-count constants `NR_USB_ENDPOINTS` / `NR_PXA_ENDPOINTS`.
- Dependencies: USB gadget/OTG types, MMIO primitives, spinlocks, and the static `memory` object defined in the `.c` file, which the endpoint-construction macros reference directly.
- Integration role: this header is the architectural key for the 27x driver. It defines the split between logical gadget-visible endpoints and physical controller endpoints, plus the per-endpoint locks and cached mapping pointers used throughout the implementation.
- Risks: macros such as `USB_EP_DEF` and `PXA_EP_DEF` depend on the global static `memory` symbol, tightly coupling declaration order and preventing easy reuse. The hardcoded `NR_USB_ENDPOINTS` and `NR_PXA_ENDPOINTS` make the driver’s supported gadget topologies explicit and limited.
- Study notes: read the large comment block above `PXA_EP_DEF`; it explains why the driver duplicates physical endpoint definitions for different `(config, interface, altsetting)` tuples. That comment is essential context for understanding the unusual matching logic in `pxa27x_udc.c`.
