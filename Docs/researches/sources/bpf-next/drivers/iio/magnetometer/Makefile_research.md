# Research: sources/bpf-next/drivers/iio/magnetometer/Makefile

Source group: `group-001957-693a5d6d5ddf`
Grouped report: `Docs/researches/groups/group-001957-693a5d6d5ddf_research.md`

## `sources/bpf-next/drivers/iio/magnetometer/Makefile`
- Purpose: maps magnetometer Kconfig symbols to object files and composite modules.
- Important symbols/config: `obj-$(CONFIG_...)`, composite `st_magn-y`, and separate I2C/SPI frontends for shared cores (`bmc150`, `hmc5843`, `rm3100`). Integration role: build glue matching the Kconfig structure. Risks/study notes: shared-core modules rely on symbol namespaces/imports and must stay aligned with exported APIs.
