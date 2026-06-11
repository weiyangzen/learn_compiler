# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/Makefile

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/Makefile`
Purpose: build composition for the stmmac subsystem. Important symbols: `stmmac-objs` lists the common core object set, optional `stmmac_selftests.o`, and many `obj-$(CONFIG_DWMAC_*)` glue drivers; comment notes ordering matters and generic driver must be last. Integration role: encodes the split between reusable MAC/DMA logic and thin platform/PCI adapters. Study notes: this file is the quickest map of subsystem breadth; `stmmac-platform.o` and `stmmac-pci.o` are umbrella transport layers, while individual `dwmac-*` files contribute SoC glue.
