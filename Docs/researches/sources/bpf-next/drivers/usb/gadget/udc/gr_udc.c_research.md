# Research: sources/bpf-next/drivers/usb/gadget/udc/gr_udc.c

Source group: `group-003425-475682b3b8e9`
Grouped report: `Docs/researches/groups/group-003425-475682b3b8e9_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/gr_udc.c`
- Purpose: DMA-only USB gadget driver for Aeroflex Gaisler GRUSBDC platform cores. It supports separate IN/OUT endpoint banks, threaded IRQ handling, debugfs state dumping, and explicit ep0 request handling.
- Important symbols/configuration: big-endian register access via `gr_read32()`/`gr_write32()`; descriptor-chain builders `gr_setup_out_desc_list()` and `gr_setup_in_desc_list()`; queue/finish helpers `gr_queue()`, `gr_start_dma()`, `gr_dma_advance()`, `gr_finish_request()`; ep0 logic in `gr_ep0_setup()` plus request-specific helpers like `gr_device_request()` and `gr_endpoint_request()`.
- Data path: every transfer is DMA-backed. IN requests create fully enabled descriptor chains and complete on the last packet; OUT requests enable descriptors incrementally so the driver can detect short packets and setup packets. Odd-sized OUT tails can spill into `ep->tailbuf` and be copied back on completion.
- Control/state integration: ep0 is modeled as separate hardware `epo[0]` and `epi[0]` endpoints, but Linux gadget drivers see `gadget.ep0 = &epi[0].ep`. VBUS, reset, suspend/resume, remote wakeup, and pullup control are handled directly in the UDC layer, with gadget callbacks invoked as state changes occur.
- Dependencies: tied to `gr_udc.h` register/descriptor definitions, device-tree endpoint buffer-size properties (`epobufsizes`, `epibufsizes`), DMA pool APIs, USB gadget core, threaded platform IRQs, and optional debugfs under `CONFIG_USB_GADGET_DEBUG_FS`.
- Risks visible here: `gr_queue()` DMA-maps the request before descriptor setup and on setup failure returns without unmapping, so mapping leaks are possible; completion logic for odd-length OUT requests depends on bounce-buffer bookkeeping (`evenlen`/`oddlen`) and is worth auditing for off-by-one cases; endpoint enable validation depends on buffer-size bits already present in `epctrl`, so stale or unexpected hardware reset state could reject otherwise valid descriptors.
- Study notes: this is the cleanest of the three drivers structurally. The main ideas are separate IN/OUT endpoint objects, descriptor-driven DMA, and a state machine where ep0 OUT requests are reused both for setup packets and OUT data/status stages.
