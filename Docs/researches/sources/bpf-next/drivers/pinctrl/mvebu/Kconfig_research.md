# Research: sources/bpf-next/drivers/pinctrl/mvebu/Kconfig

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/Kconfig`
- Defines the shared `PINCTRL_MVEBU` umbrella and per-SoC enable flags for Marvell pinctrl drivers.
- Most SoC options just select `PINCTRL_MVEBU`; `PINCTRL_ARMADA_37XX` is separate and selects `GENERIC_PINCONF`, `MFD_SYSCON`, `PINCONF`, and `PINMUX`, reflecting its custom standalone implementation.
- Integration role: feature matrix for the `mvebu` directory and a hint that Armada 37xx does not use exactly the same lightweight core path as earlier MPP-based chips.
