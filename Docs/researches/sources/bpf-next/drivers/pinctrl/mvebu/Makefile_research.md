# Research: sources/bpf-next/drivers/pinctrl/mvebu/Makefile

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/Makefile`
- Build map for Marvell pinctrl drivers.
- `pinctrl-mvebu.o` is the common core for `CONFIG_PINCTRL_MVEBU`; individual SoC object files are added by their config symbols, with Armada 37xx as its own object alongside the simpler table-driven variants.
- Study note: this matches the Kconfig split between the common MPP-based drivers and the standalone Armada 37xx implementation.
