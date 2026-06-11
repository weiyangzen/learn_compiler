# Research: sources/bpf-next/drivers/usb/host/uhci-platform.c

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/uhci-platform.c`
Generic platform-driver glue for non-PCI UHCI, initializing generic reset hooks, optional DT-provided port count, Aspeed quirks, clock/reset resources, DMA mask coercion, MMIO mapping, and IRQ registration through `uhci_platform_hc_driver`. Dependencies are OF/platform/clock/reset frameworks plus shared UHCI core; integration mirrors the GRLIB path but is broader and device-tree driven. Risks include sparse DT contract (`#ports`, compat strings), clock/reset ordering during remove/error unwinds, and dependence on core code to correctly interpret non-PCI register layouts.
