# Research: sources/bpf-next/drivers/gpio/gpio-tps68470.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tps68470.c`
- Purpose: GPIO driver for TPS68470 PMIC, covering 7 regular GPIOs plus 3 fixed logic outputs.
- Important symbols/config: split between `GPDO` and `SGPO`, per-regular-pin mode register `TPS68470_GPIO_CTL_REG_A(offset)`, named lines array, optional `daisy-chain-enable` property.
- Dependencies/integration: uses parent regmap from the MFD and registers as a platform child.
- Risks/study notes: probe-time `daisy-chain-enable` forces GPIO1 and GPIO2 into input mode; error logging in `get()` reports `TPS68470_REG_SGPO` even when the failing read may have been from `GPDO`.
