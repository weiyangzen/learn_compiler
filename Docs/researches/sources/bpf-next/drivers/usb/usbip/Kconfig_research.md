# Research: sources/bpf-next/drivers/usb/usbip/Kconfig

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/Kconfig`
- Purpose: build-time configuration for USB/IP core, virtual host controller, host exporter, and virtual device controller.
- Important symbols/configuration: `USBIP_CORE` selects `USB_COMMON` and `SGL_ALLOC`; `USBIP_VHCI_HC_PORTS` and `USBIP_VHCI_NR_HCS` size the virtual host topology; `USBIP_DEBUG` gates `DEBUG` compile-time logging.
- Dependencies: network stack for all USB/IP, `USB` for VHCI/host, `USB_GADGET` for VUDC.
- Integration role: these symbols control which objects the Makefile emits and define constants consumed in headers such as `vhci.h`.
- Risks: port/controller sizing materially changes memory footprint and sysfs surface; `USBIP_DEBUG` changes logging volume globally.
- Study notes: VHCI port count is per virtual controller, then doubled at runtime because each controller exposes separate USB2 and USB3 root hubs.
