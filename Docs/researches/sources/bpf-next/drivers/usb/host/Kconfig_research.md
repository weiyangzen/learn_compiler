# Research: sources/bpf-next/drivers/usb/host/Kconfig

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/Kconfig`
- Purpose: Kconfig menu for USB host controller drivers and platform-specific glue.
- Important symbols/config: top-level EHCI/OHCI/UHCI/XHCI switches plus many SoC-specific options; notable here are `USB_HCD_BCMA`, `USB_EHCI_HCD_AT91`, `USB_EHCI_BRCMSTB`, `USB_EHCI_EXYNOS`, `USB_EHCI_FSL`, `XPS_USB_HCD_XILINX`, and `USB_EHCI_HCD_PLATFORM`.
- Dependencies/integration: controls which objects in `drivers/usb/host/Makefile` build and which platform/bus glue drivers become available; several entries `select` shared helpers like `USB_XHCI_PLATFORM` or endian options.
- Risks: multiple legacy/deprecated options remain selectable; build dependencies and `default y` choices can implicitly enable controller glue on specific architectures.
- Study notes: this file is the build-time map for the host-side files in this work item; match each config symbol to `obj-*` lines in the Makefile.
