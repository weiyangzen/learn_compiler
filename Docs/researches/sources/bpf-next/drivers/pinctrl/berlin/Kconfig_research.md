# Research: sources/bpf-next/drivers/pinctrl/berlin/Kconfig

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/berlin/Kconfig`
Purpose: Kconfig entrypoint for Marvell/Synaptics Berlin-family pinctrl drivers. Important configuration: `PINCTRL_BERLIN` is the hidden core switch selecting `PINMUX` and `REGMAP_MMIO`; SoC options `PINCTRL_AS370`, `PINCTRL_BERLIN_BG2`, `PINCTRL_BERLIN_BG2CD`, `PINCTRL_BERLIN_BG2Q`, and `PINCTRL_BERLIN_BG4CT` depend on OF and select the core. Integration role: gates compilation of the shared Berlin core and SoC-specific pin tables. Risks/study notes: BG2/BG2CD/BG2Q are `def_bool` on machine symbols, while AS370/BG4CT are user-visible booleans, so enablement model differs across platforms.
