# Research: sources/bpf-next/drivers/tty/serial/sc16is7xx.h

Source group: `group-003387-bb41c80e4280`
Grouped report: `Docs/researches/groups/group-003387-bb41c80e4280_research.md`

## `sources/bpf-next/drivers/tty/serial/sc16is7xx.h`
- Purpose: shared public header for the SC16IS7xx common core and transport drivers.
- Important symbols/configuration: `SC16IS7XX_MAX_PORTS`, `struct sc16is7xx_devtype`, exported devtype instances, exported `sc16is7xx_regcfg`, DT match table, regmap naming/mask helpers, and common `probe/remove` entry points.
- Dependencies: only basic kernel types plus regmap and OF device-table declarations.
- Integration role: frontends include this to discover variant metadata and to construct transport-specific regmaps before calling the common core.
- Risks: the interface is intentionally narrow; most chip-specific behavior lives in the `.c` file, so consumers must not assume more than port count/GPIO count and regmap helper semantics.
- Study notes: this header defines the ABI between `sc16is7xx.c` and the SPI/I2C wrapper drivers.
