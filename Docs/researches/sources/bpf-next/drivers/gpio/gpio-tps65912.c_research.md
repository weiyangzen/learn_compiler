# Research: sources/bpf-next/drivers/gpio/gpio-tps65912.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tps65912.c`
- Purpose: bidirectional GPIO driver for five TPS65912 PMIC lines.
- Important symbols/config: `get_direction`, `direction_input`, `direction_output`, `get`, and `set` all manipulate `TPS65912_GPIO1 + offset` register bits (`GPIO_CFG_MASK`, `GPIO_SET_MASK`, `GPIO_STS_MASK`).
- Dependencies/integration: parent `struct tps65912` regmap from the PMIC MFD.
- Risks/study notes: deliberately thin wrapper with no IRQ or extra pin configuration; correctness depends entirely on the parent MFD register definitions and access ordering.
