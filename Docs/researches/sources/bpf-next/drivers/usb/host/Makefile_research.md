# Research: sources/bpf-next/drivers/usb/host/Makefile

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/Makefile`
- Purpose: build map from Kconfig symbols to host-controller objects and per-driver composite object lists.
- Important symbols/config: composite lists like `xhci-hcd-y`, `xhci-plat-hcd-y`, `fhci-y`; conditional additions for `CONFIG_USB_XHCI_DBGCAP`, `CONFIG_DEBUG_FS`, `CONFIG_USB_XHCI_SIDEBAND`, and `CONFIG_USB_XHCI_RZV2M`.
- Dependencies/integration: ties the Kconfig symbols to actual objects such as `bcma-hcd.o`, `ehci-atmel.o`, `ehci-brcm.o`, `ehci-exynos.o`, `ehci-fsl.o`, and the core `ehci-hcd.o`.
- Risks: platform features can silently extend a composite object via `ifneq`, so final linkage depends on config combinations rather than a single symbol.
- Study notes: `ehci-hcd.o` is the shared core; platform files generally override pieces of the generic `hc_driver` and register their own platform drivers.
