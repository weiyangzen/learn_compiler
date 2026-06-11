# Research: sources/bpf-next/drivers/net/ethernet/rdc/Makefile

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/rdc/Makefile`
- Purpose: build mapping for RDC Ethernet drivers.
- Important symbols/config: `obj-$(CONFIG_R6040) += r6040.o`.
- Dependencies/integration: tied directly to the `R6040` Kconfig symbol.
- Risks/study notes: single-object driver; no split compilation units.
