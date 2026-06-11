# Research: sources/bpf-next/drivers/net/ethernet/stmicro/Makefile

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/Makefile`
Purpose: make-level entry point for the STMicro subtree. Important symbol: `obj-$(CONFIG_STMMAC_ETH) += stmmac/` makes the whole `stmmac` directory conditional on the core driver option. Integration role: no logic beyond directory inclusion. Study note: disabling `STMMAC_ETH` removes both the common core and all glue drivers beneath it.
