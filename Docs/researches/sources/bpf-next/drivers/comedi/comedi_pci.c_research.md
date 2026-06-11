# Research: sources/bpf-next/drivers/comedi/comedi_pci.c

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/comedi/comedi_pci.c`
- Purpose: PCI-specific utility layer for Comedi drivers, wrapping common enable/disable, detach, auto-config, and dual registration flows.
- Important symbols: `comedi_to_pci_dev()`, `comedi_pci_enable()/disable()`, `comedi_pci_detach()`, `comedi_pci_auto_config()/auto_unconfig()`, and `comedi_pci_driver_register()/unregister()`.
- Dependencies: PCI core, Comedi auto-config APIs, and `linux/comedi/comedi_pci.h`.
- Integration role: intended for low-level PCI Comedi drivers’ probe/remove and module init/exit paths; centralizes region claiming and generic detach cleanup.
- Risks: `comedi_pci_enable()`/`comedi_pci_disable()` are explicitly non-nestable; `pci_request_regions()` uses `dev->board_name`, so drivers must initialize that meaningfully before enabling; `comedi_pci_detach()` only handles the common case of a single `dev->mmio` mapping plus IRQ.
- Study notes: this file is deliberately thin; the real device-specific behavior lives in individual PCI Comedi drivers, while this layer standardizes the repetitive scaffolding.
