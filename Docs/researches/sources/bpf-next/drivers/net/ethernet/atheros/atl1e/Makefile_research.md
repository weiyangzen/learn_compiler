# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1e/Makefile

Source group: `group-002396-08b0e7c92da5`
Grouped report: `Docs/researches/groups/group-002396-08b0e7c92da5_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1e/Makefile`
Purpose: Kbuild linkage for the older `atl1e` driver.
Important symbols/configuration: `CONFIG_ATL1E` selects build; `atl1e.o` links `atl1e_main.o`, `atl1e_hw.o`, `atl1e_ethtool.o`, and `atl1e_param.o`. Integration note: unlike `atl1c`, this build includes a separate parameter module, indicating runtime tunables exist outside the visible subset.
