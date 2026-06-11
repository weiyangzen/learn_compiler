# Research: sources/bpf-next/drivers/phy/eswin/Makefile

Source group: `group-002975-bd814b3aed9f`
Grouped report: `Docs/researches/groups/group-002975-bd814b3aed9f_research.md`

## `sources/bpf-next/drivers/phy/eswin/Makefile`
Purpose: build glue for the ESWIN SATA PHY.

Important symbols/configuration: `obj-$(CONFIG_PHY_EIC7700_SATA) += phy-eic7700-sata.o`.

Dependencies: tied only to `CONFIG_PHY_EIC7700_SATA`.

Integration role: standard kernel directory object selection.

Risks: none visible.

Study notes: the subtree currently exposes a single PHY implementation.
