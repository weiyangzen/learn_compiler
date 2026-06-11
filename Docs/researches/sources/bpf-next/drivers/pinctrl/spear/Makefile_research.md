# Research: sources/bpf-next/drivers/pinctrl/spear/Makefile

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/Makefile`
- Purpose: Kbuild wiring for SPEAr pinctrl sources.
- Important symbols/config: always builds `pinctrl-spear.o`; conditionally adds PLGPIO and SoC-specific table files.
- Integration role: the core pinmux helper is mandatory within the directory, while specific SoC descriptions and GPIO block support are feature-gated.
- Study notes: this split matches the architecture in `pinctrl-spear.c`/`.h`, where SoC data is passed into a common probe.
