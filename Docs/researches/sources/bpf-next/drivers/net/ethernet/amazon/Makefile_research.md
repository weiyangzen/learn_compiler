# Research: sources/bpf-next/drivers/net/ethernet/amazon/Makefile

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/Makefile`
- Purpose: top-level make dispatch for Amazon Ethernet drivers.
- Important symbols/configuration: `obj-$(CONFIG_ENA_ETHERNET) += ena/`.
- Dependencies: `CONFIG_ENA_ETHERNET` from Kconfig.
- Integration role: includes the ENA subdirectory only when enabled.
- Risks: none; straightforward build plumbing.
- Study notes: confirms ENA is the only Amazon Ethernet driver in this subset.
