# Research: sources/bpf-next/drivers/usb/renesas_usbhs/mod_gadget.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/mod_gadget.c`
- Purpose: USB gadget/UDC implementation for Renesas USBHS.
- Important symbols/config: `struct usbhsg_gpriv`, endpoint wrapper `struct usbhsg_uep`, request wrapper `struct usbhsg_request`, endpoint ops (`usbhsg_ep_ops`), gadget ops (`usbhsg_gadget_ops`), control-request handlers for standard requests, and start/stop glue (`usbhsg_try_start/stop()`).
- Dependencies/integration: builds on `pipe` and `fifo` layers for actual data movement, registers a UDC with `usb_add_gadget_udc()`, optionally binds a legacy transceiver via `devm_usb_get_phy()`, and uses the common hotplug path via `vbus_session`.
- Risks/study notes: wedge state is stored at gadget scope, not per-endpoint; queue giveback crosses the shared USBHS spinlock boundary deliberately; control handling mixes internal standard-request emulation with delegation to gadget driver `setup()`.
