# Research: sources/bpf-next/drivers/usb/gadget/udc/cdns2/Kconfig

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/Kconfig`
- Purpose: build-time option for the Cadence USBHS PCI gadget controller.
- Important configuration: `CONFIG_USB_CDNS2_UDC` is `tristate`, depends on `USB_PCI && ACPI && HAS_DMA`, and builds module `cdns2-udc-pci.ko`.
- Integration role: selects the PCI/ACPI Cadence high-speed gadget controller support.
- Study notes: unlike Broadcom BDC, this targets PCI-based USB2 HS hardware, not a SoC-local USB3 block.
