# Research: sources/bpf-next/drivers/usb/dwc3/Kconfig

Source group: `group-003409-85fd72afa573`
Grouped report: `Docs/researches/groups/group-003409-85fd72afa573_research.md`

## `sources/bpf-next/drivers/usb/dwc3/Kconfig`
- Purpose: Kconfig surface for DWC3 core and glue drivers. It selects the core feature set, operational mode, optional ULPI/debug support, and platform-specific wrappers.
- Important symbols/configuration: `USB_DWC3` is the root tristate; mode choice is `USB_DWC3_HOST`, `USB_DWC3_GADGET`, or `USB_DWC3_DUAL_ROLE`; optional `USB_DWC3_ULPI`; many platform glue tristates such as `USB_DWC3_PCI`, `USB_DWC3_QCOM`, `USB_DWC3_APPLE`, `USB_DWC3_GOOGLE`. Several entries `default USB_DWC3`, and some `select USB_ROLE_SWITCH` or `REGMAP_MMIO`.
- Dependencies: depends on core USB/GADGET presence, DMA capability, EXTCON, OF/ACPI/arch symbols, and per-platform prerequisites.
- Integration role: drives which objects in `drivers/usb/dwc3/Makefile` are built, and therefore which subsystems of DWC3 are compiled into the kernel. It also encodes mode exclusivity and feature expectations that the C sources will assume.
- Risks: help text explicitly notes feature regression when choosing host-only or gadget-only mode. Choice defaults vary by the availability of `USB` and `USB_GADGET`, so build behavior changes with global kernel config.
- Study notes: read this before the Makefile; it explains why `host.o`, `gadget.o`, `drd.o`, and glue objects are conditionally present.
