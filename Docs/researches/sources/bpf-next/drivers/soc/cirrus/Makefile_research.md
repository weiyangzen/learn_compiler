# Research: sources/bpf-next/drivers/soc/cirrus/Makefile

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/cirrus/Makefile`
- Purpose: always builds the EP93xx SoC driver inside this directory when architecture scope includes it.
- Important symbols/config: `obj-y += soc-ep93xx.o`.
- Dependencies/integration: unconditional within the directory.
- Risks: relies on upper-level make/Kconfig gating.
