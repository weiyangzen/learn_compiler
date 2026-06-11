# Research: sources/bpf-next/drivers/usb/gadget/udc/renesas_usbf.c

Source group: `group-003429-6c4613e27c75`
Grouped report: `Docs/researches/groups/group-003429-6c4613e27c75_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/renesas_usbf.c`
- Purpose: Renesas USBF gadget driver for RZ/N1-style function hardware, implementing a detailed EP0 control-state machine, fixed endpoint inventory, PIO and DMA data paths, bridge-level DMA completion handling, suspend/resume, and standard request interception.
- Important symbols/configuration: `struct usbf_udc`, `struct usbf_ep`, `struct usbf_req`, `enum usbf_ep0state`; the fixed endpoint capability/RAM table `usbf_ep_info[]`; transfer engines `usbf_ep0_pio_*()`, `usbf_epn_pio_*()`, `usbf_epn_dma_*()`; control-request helpers `usbf_req_get_status()`, `usbf_req_set_address()`, `usbf_req_set_configuration()`.
- Dependencies: Gadget/composite core, DMA mapping, two IRQ domains (`usbf_epc_irq` for USB/EPC and `usbf_ahb_epc_irq` for bridge/DMA), runtime PM, OF platform resources, and direct MMIO access to EPC plus AHB-bridge blocks.
- Integration role: This is a self-contained UDC implementation with much more explicit transfer staging than the other Renesas drivers. It owns EP0 protocol sequencing itself instead of delegating most standard requests to the gadget driver.
- Risks: `usbf_ep_queue()` rejects requests with `NULL` buffers even for zero-length transfers, which is stricter than many gadget drivers expect; DMA IN/OUT flows rely on cross-IRQ handoff via `bridge_on_dma_end`, so interrupt ordering is correctness-critical; dequeuing EP0 intentionally stalls and nukes the control endpoint because the state machine cannot recover mid-transaction.
- Study notes: The best entry point is the endpoint table plus `usbf_handle_ep0_setup()` and `usbf_ep0_interrupt()`. For non-control traffic, track `usbf_epn_start_queue() -> usbf_ep_process_queue() -> {pio,dma}_*()`.
