# Research: sources/bpf-next/drivers/staging/iio/addac/Kconfig

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/iio/addac/Kconfig`
- Purpose: defines the ADT7316/17/18 and ADT7516/17/19 mixed temp/ADC/DAC family plus transport-specific frontends.
- Key symbols/config: core `CONFIG_ADT7316`; optional `CONFIG_ADT7316_SPI` default `y` and `CONFIG_ADT7316_I2C`; bus-specific symbols depend on both bus support and the core symbol.
- Dependencies/integration: separates common logic from SPI/I2C transport wrappers.
- Risks/study notes: transport enablement is modularized cleanly; users can build only the desired bus frontend.
