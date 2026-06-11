# Research: sources/bpf-next/drivers/net/ethernet/spacemit/Makefile

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/spacemit/Makefile`
Purpose: build wiring for the vendor subtree. Important symbol: `obj-$(CONFIG_SPACEMIT_K1_EMAC) += k1_emac.o` ties the Kconfig symbol to the driver object. Integration role: no logic, but this is the only compilation hook for the SpacemiT MAC in this directory. Study note: if `SPACEMIT_K1_EMAC` is off, none of the K1 driver code is linked.
