# Research: sources/bpf-next/drivers/gpib/eastwood/Makefile

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/eastwood/Makefile`
- Purpose: builds the Fluke/Eastwood platform driver when `CONFIG_GPIB_FLUKE` is enabled.
- Important symbols/config: `obj-$(CONFIG_GPIB_FLUKE) += fluke_gpib.o`.
- Integration role: only one compilation unit is exposed for this family; board variants are selected at runtime by different `gpib_interface` registrations inside that unit.
- Study notes: compare with `fmh_gpib`, which uses the same “multiple interface personalities in one object” pattern.
