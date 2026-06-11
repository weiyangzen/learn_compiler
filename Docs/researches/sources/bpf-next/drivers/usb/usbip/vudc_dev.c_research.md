# Research: sources/bpf-next/drivers/usb/usbip/vudc_dev.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/vudc_dev.c`
- Purpose: core VUDC device implementation: gadget/endpoint ops, event-handler callbacks, URB wrapper allocation, and platform probe/remove.
- Important symbols: `alloc_urbp()` / `free_urbp_and_urb()`, endpoint search `vudc_find_endpoint()`, gadget ops (`vgadget_pullup`, `vgadget_udc_start`, `vgadget_udc_stop`), endpoint ops (`vep_queue`, `vep_dequeue`, halt/wedge), event callbacks (`vudc_shutdown`, `vudc_device_reset`), and `vudc_probe()`.
- Dependencies: USB gadget core, platform bus, USB/IP common event model, transfer timer init.
- Integration role: exposes a software UDC to gadget drivers, and uses USB/IP transport/event machinery to connect that emulated gadget to remote VHCI clients.
- Risks: `pullup` is the switch that starts/stops event handling and descriptor caching, so gadget-driver sequencing matters; shutdown/reset paths must stop activity and optionally invoke gadget disconnect/reset callbacks outside locks; endpoint queueing is simple FIFO without hardware backpressure.
- Study notes: `init_vudc_hw()` synthesizes endpoint names/capabilities and marks all non-ep0 endpoints as bulk/int/iso capable; `dev_pm_syscore_device` is not involved here, unlike VHCI’s client-side virtual devices.
