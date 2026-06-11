# Research: sources/bpf-next/drivers/net/ethernet/sis/Makefile

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sis/Makefile`
- Purpose: build wiring for SiS drivers.
- Important symbols/configuration: `obj-$(CONFIG_SIS190) += sis190.o`, `obj-$(CONFIG_SIS900) += sis900.o`.
- Dependencies: direct mapping from Kconfig symbols.
- Integration role: confirms two separate driver objects under the SiS vendor subtree.
- Risks: none.
- Study notes: since the corresponding `.c` files are not present in this prompt, this is only useful for build integration context.
