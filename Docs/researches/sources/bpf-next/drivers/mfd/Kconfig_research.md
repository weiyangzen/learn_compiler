# Research: sources/bpf-next/drivers/mfd/Kconfig

Source group: `group-002284-e4510d47e2e8`
Grouped report: `Docs/researches/groups/group-002284-e4510d47e2e8_research.md`

## `sources/bpf-next/drivers/mfd/Kconfig`
- Purpose: build-time menu for MFD drivers; in this subset it defines the selectable configuration symbols for Marvell PMIC/MFD support and the shared `MFD_CORE`.
- Important symbols/configuration: `MFD_CORE` is a tristate that selects `IRQ_DOMAIN`; `MFD_88PM800` and `MFD_88PM805` are tristates depending on `I2C` and selecting `REGMAP_I2C`, `REGMAP_IRQ`, and `MFD_CORE`; `MFD_88PM860X` is a `bool` depending on `I2C=y`; `MFD_88PM886_PMIC` is a `bool` depending on `I2C=y` and `OF`.
- Dependencies: each Marvell symbol wires in core kernel subsystems (`REGMAP_I2C`, `REGMAP_IRQ`, `MFD_CORE`) and constrains whether the driver may be modular.
- Integration role: determines which objects from `drivers/mfd/Makefile` are built and whether they are built-in or loadable modules.
- Risks: `MFD_88PM860X` and `MFD_88PM886_PMIC` being `bool` force built-in usage and exclude module deployment; `MFD_CORE` defaults to `n` and relies on selection by leaf drivers.
- Study notes: the help text consistently frames these as core APIs only, with functional child drivers enabled elsewhere.
