# Research: sources/bpf-next/drivers/dma/ti/Makefile

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/Makefile`
Maps TI DMA Kconfig symbols to object files and defines the aggregated `k3-psil-lib.o` from SoC-specific PSI-L map sources plus `k3-psil.c`. Important build detail: `obj-$(CONFIG_TI_K3_PSIL)` produces a library-style object from many per-SoC map files, while crossbar and glue-layer objects are conditionally built separately. Integration role: ties the TI DMA subtree together at link time. Study note: this file is the quickest inventory of which source implements which feature family.
