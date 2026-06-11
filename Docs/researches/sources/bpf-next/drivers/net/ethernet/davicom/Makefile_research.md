# Research: sources/bpf-next/drivers/net/ethernet/davicom/Makefile

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/davicom/Makefile`
Purpose: build glue for Davicom drivers.
Important symbols/configuration: `obj-$(CONFIG_DM9000) += dm9000.o` and `obj-$(CONFIG_DM9051) += dm9051.o`.
Dependencies/integration: pairs directly with the Davicom Kconfig symbols.
Risks: none visible.
Study notes: confirms both Davicom drivers build as separate objects; no further source was provided in this work item.
