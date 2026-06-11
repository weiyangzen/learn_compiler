# Research: sources/bpf-next/drivers/gpio/gpio-ts4900.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ts4900.c`
- Purpose: I2C/regmap GPIO driver for Technologic Systems FPGA-core GPIO blocks.
- Important symbols/config: per-pin register bits `TS4900_GPIO_OE`, `OUT`, and compatible-selected input bit (`TS4900_GPIO_IN` or `TS7970_GPIO_IN`), glitch-avoidance ordering in direction transitions.
- Dependencies/integration: I2C regmap with 16-bit register addresses, optional `ngpios` property, OF compatible selects board input semantics.
- Risks/study notes: several `regmap_read()` calls ignore the return value before using `reg`; output direction changes rely on specific register layout to avoid line glitches.
