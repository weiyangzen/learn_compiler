# Research: sources/bpf-next/drivers/usb/gadget/function/u_ether.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_ether.h`
- Purpose: public API and shared definitions for Ethernet-over-USB gadget links.
- Key symbols: `USB_ETHERNET_MODULE_PARAMETERS()` defines standard module params (`qmult`, `dev_addr`, `host_addr`); `struct gether` is the USB-side link object with endpoints, framing hooks, CDC filter, fixed-bundle parameters, and suspend/open/close callbacks.
- Exported interface: setup/register/attach/detach helpers for netdevs, address getters/setters, interface-name helpers, suspend/resume, and connect/disconnect.
- Dependencies: USB composite, USB CDC, Linux netdevice, and `err.h`.
- Integration role: class-specific functions embed `struct gether`, set descriptors/endpoints/framing behavior, then call `gether_connect()` when the configuration becomes active.
- Risks: interface-name setter requires exactly one `%d` placeholder; callers must satisfy that contract or bind may fail. `can_support_ecm()` only checks altsetting support and explicitly leaves controller-specific quirks to callers.
- Study notes: `DEFINE_FREE(detach_gadget, ...)` enables scope-based cleanup patterns for temporary gadget attachment. `gether_bitrate()` gives a theoretical speed estimate for descriptors/status reporting.
