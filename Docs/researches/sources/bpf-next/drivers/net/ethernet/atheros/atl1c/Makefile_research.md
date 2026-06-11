# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1c/Makefile

Source group: `group-002396-08b0e7c92da5`
Grouped report: `Docs/researches/groups/group-002396-08b0e7c92da5_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1c/Makefile`
Purpose: Kbuild aggregation for the `atl1c` driver object.
Important symbols/configuration: `obj-$(CONFIG_ATL1C)` controls build inclusion; final `atl1c.o` is linked from `atl1c_main.o`, `atl1c_hw.o`, and `atl1c_ethtool.o`. Integration role is minimal but it defines the compilation boundary for the visible driver subset.
