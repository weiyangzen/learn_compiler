# Research: sources/bpf-next/drivers/dpll/zl3073x/Kconfig

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/Kconfig`
Purpose: build-time feature selection for the Microchip ZL3073x family core plus I2C/SPI transports. Important config: `CONFIG_ZL3073X` depends on `NET`, selects `DPLL`, `NET_DEVLINK`, `REGMAP`; transport variants select `REGMAP_I2C` or `REGMAP_SPI` and the core symbol. Integration/risk: transport modules are thin wrappers over the shared core, so wrong config combinations mostly affect build coverage and module packaging rather than runtime logic.
