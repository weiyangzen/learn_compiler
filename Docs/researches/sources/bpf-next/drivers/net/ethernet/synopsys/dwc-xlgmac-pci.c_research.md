# Research: sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-pci.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-pci.c`
PCI front-end for XLGMAC: enables the device, maps the first non-empty BAR, sets bus mastering, packages IRQ/MMIO into `xlgmac_resources`, and calls the common probe/remove helpers. It is intentionally thin; the main review point is the assumption that the first non-zero BAR is the correct MAC register window.
