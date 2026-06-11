# Research: sources/bpf-next/drivers/net/ethernet/synopsys/Makefile

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/synopsys/Makefile`
Links the XLGMAC core from `net`, `desc`, `hw`, `common`, and `ethtool` objects, with `dwc-xlgmac-pci.o` added conditionally for PCI support. It shows the layering clearly: common/core logic is bus-agnostic, PCI is just a front-end.
