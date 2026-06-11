# Research: sources/bpf-next/drivers/staging/iio/addac/Makefile

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/iio/addac/Makefile`
- Purpose: builds the ADT7316 common core and optional bus frontends.
- Key symbols/config: `adt7316.o`, `adt7316-spi.o`, `adt7316-i2c.o` behind their respective `CONFIG_*`.
- Dependencies/integration: `adt7316-spi` / `adt7316-i2c` both depend on exported `adt7316_probe()` and PM ops from the core.
- Risks/study notes: transport modules require the common object to be present.
