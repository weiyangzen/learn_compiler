# Research: sources/bpf-next/drivers/net/ethernet/arc/Makefile

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/arc/Makefile`
Purpose/symbols: Build glue selecting `arc_emac.o` from `emac_main.o emac_mdio.o` and optional `emac_rockchip.o`.
Dependencies/integration: Mirrors the Kconfig split between common core and Rockchip glue.
Risks/study notes: Minimal, but it confirms `emac_main.c` is not standalone and expects MDIO support from `emac_mdio.o`.
