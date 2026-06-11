# Research: sources/bpf-next/drivers/net/ethernet/tehuti/Makefile

Source group: `group-002664-3750faa6247f`
Grouped report: `Docs/researches/groups/group-002664-3750faa6247f_research.md`

## `sources/bpf-next/drivers/net/ethernet/tehuti/Makefile`
- Purpose: build wiring for the Tehuti driver directory.
- Important symbols: `obj-$(CONFIG_TEHUTI) += tehuti.o`; `obj-$(CONFIG_TEHUTI_TN40) += tn40xx.o`; `tn40xx-y := tn40.o tn40_mdio.o tn40_phy.o`.
- Dependencies/integration: confirms the legacy driver is a single compilation unit, while TN40xx is intentionally split into core datapath, MDIO bus setup, and PHY/phylink glue.
- Risks: no shared helper object exists between legacy and TN40xx paths, so duplicated hardware knowledge across files is expected rather than accidental.
- Study notes: use this file to understand link-time composition before chasing symbols across the Tehuti subtree.
