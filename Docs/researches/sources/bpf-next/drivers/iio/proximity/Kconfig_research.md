# Research: sources/bpf-next/drivers/iio/proximity/Kconfig

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/proximity/Kconfig`
- Purpose: Build-time menu for IIO lightning/proximity/distance drivers in this subtree.
- Key symbols/configuration: per-driver `config` entries specify bus dependencies and `select` requirements such as `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, `REGMAP_I2C`, `RESET_CONTROLLER`, and shared `SX_COMMON`.
- Dependencies/integration: directly controls which modules in the matching `Makefile` are built; module names are documented in help text.
- Risks/study notes: the first menu is titled `"Lightning sensors"` but lives under `drivers/iio/proximity`; otherwise this is straightforward dependency metadata.
