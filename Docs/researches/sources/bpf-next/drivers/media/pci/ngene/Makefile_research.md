# Research: sources/bpf-next/drivers/media/pci/ngene/Makefile

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/ngene/Makefile`
- Purpose: build description for the nGene driver.
- Important symbols/config: aggregates `ngene-core.o ngene-i2c.o ngene-cards.o ngene-dvb.o` into `ngene.o`, gated by `CONFIG_DVB_NGENE`.
- Dependencies/integration: adds include paths for shared frontend and tuner headers, matching the heavy direct inclusion in `ngene-cards.c`.
- Risks/study notes: the single module layout means probe/runtime logic, card tables, I2C transport, and DVB helpers are tightly linked and not independently selectable.
