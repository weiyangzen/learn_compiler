# Research: sources/bpf-next/drivers/net/ethernet/tundra/Makefile

Source group: `group-002671-6a699aae842a`
Grouped report: `Docs/researches/groups/group-002671-6a699aae842a_research.md`

## `sources/bpf-next/drivers/net/ethernet/tundra/Makefile`
- Purpose: minimal build wiring for the Tundra subtree.
- Important configuration: `obj-$(CONFIG_TSI108_ETH) += tsi108_eth.o`.
- Integration role: ties the `TSI108_ETH` Kconfig symbol directly to the single driver object.
- Study notes: no split objects or helper libraries are visible here; all logic lives in `tsi108_eth.c`.
