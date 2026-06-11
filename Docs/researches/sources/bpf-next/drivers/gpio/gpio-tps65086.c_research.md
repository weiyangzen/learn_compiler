# Research: sources/bpf-next/drivers/gpio/gpio-tps65086.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tps65086.c`
- Purpose: output-only GPIO driver for four TPS65086 PMIC GPO lines.
- Important symbols/config: `struct tps65086_gpio`, register `TPS65086_GPOCTRL`, line bits are `BIT(4 + offset)`, output-only template chip.
- Dependencies/integration: child platform driver layered on parent `struct tps65086` regmap from the MFD core.
- Risks/study notes: functionality is intentionally minimal: no input path, no pin config, and `direction_output()` is just an initial-value write into the same register used by `set()`.
