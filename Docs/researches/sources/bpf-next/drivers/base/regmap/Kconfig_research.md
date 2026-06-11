# Research: sources/bpf-next/drivers/base/regmap/Kconfig

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/regmap/Kconfig`
- Purpose: Kconfig surface for enabling regmap core and bus/backend-specific regmap transports, plus KUnit hooks.
- Important symbols/configuration: `REGMAP` is hidden and defaults on when any concrete backend is enabled; `REGMAP_KUNIT` depends on `KUNIT && REGMAP` and selects `REGMAP_RAM`; `REGMAP_BUILD` is a KUnit-only escape hatch to force regmap build without a real driver; backend symbols include `REGMAP_I2C`, `REGMAP_SPI`, `REGMAP_MMIO`, `REGMAP_IRQ`, `REGMAP_SOUNDWIRE`, `REGMAP_I3C`, `REGMAP_MDIO`, `REGMAP_FSI`, etc.
- Dependencies: each transport/backend depends on its subsystem (`I2C`, `SPI`, `SOUNDWIRE`, `PHYLIB`, `FSI`, etc); `REGMAP_IRQ` selects `IRQ_DOMAIN`.
- Integration role: defines which regmap pieces get compiled and which tests can be built in isolation.
- Risks: `REGMAP` being hidden means most consumers must select backend symbols correctly; `REGMAP_BUILD` exists because normal KUnit dependency propagation is insufficient.
- Study notes: no user-facing policy beyond tests; transport symbols are mostly tristates to match drivers.
