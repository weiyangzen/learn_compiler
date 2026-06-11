# Research: sources/bpf-next/drivers/iio/resolver/Makefile

Source group: `group-001962-83f562f2aaad`
Grouped report: `Docs/researches/groups/group-001962-83f562f2aaad_research.md`

## `sources/bpf-next/drivers/iio/resolver/Makefile`
- Purpose: build glue for resolver drivers.
- Important symbols/config: `obj-$(CONFIG_AD2S90)`, `obj-$(CONFIG_AD2S1200)`, `obj-$(CONFIG_AD2S1210)`.
- Dependencies/integration: directly matches the Kconfig symbols and module naming.
- Risks/study notes: no composite objects; each config maps 1:1 to a single driver object.
