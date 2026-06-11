# Research: sources/bpf-next/drivers/usb/gadget/udc/bdc/Kconfig

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/Kconfig`
- Purpose: build-time switch for the Broadcom USB3 BDC gadget controller driver.
- Important configuration: `CONFIG_USB_BDC_UDC` is `tristate`, depends on `USB_GADGET && HAS_DMA`, and defaults to `ARCH_BRCMSTB`.
- Integration role: enables compilation/packaging of the `bdc` driver as built-in or module.
- Study notes: no runtime behavior here; the main signal is that the driver assumes DMA-capable Broadcom STB-class hardware.
