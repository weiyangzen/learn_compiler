# Research: sources/bpf-next/sound/soc/img/Makefile

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/img/Makefile`
- Purpose: Kbuild mapping for IMG audio drivers.
- Important symbols/configuration: each `CONFIG_SND_SOC_IMG_*` symbol maps to its corresponding object; `CONFIG_SND_SOC_IMG_PISTACHIO_INTERNAL_DAC` builds `pistachio-internal-dac.o`.
- Dependencies: mirrors the Kconfig entries exactly.
- Integration role: assembles the IMG controller and codec modules independently.
- Risks: none beyond standard symbol/object coupling.
- Study notes: confirms the digital transport drivers are separate objects rather than one monolithic platform driver.
