# Research: sources/bpf-next/drivers/regulator/rt5133-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rt5133-regulator.c`
- Purpose: feature-rich I2C driver for RT5133/RT5133A multi-LDO PMIC, combining regulators, a 3-line GPIO chip, and threaded IRQ handling over a CRC-protected SMBus transport.
- Important symbols/configuration: `regulator_data[]` selects between RT5133 and RT5133A by vendor nibble and changes LDO8 voltage table; `rt5133_regmap_bus` implements custom CRC8 framed reads/writes with 1-byte max raw access; regulator arrays include a special inverted-enable `"base"` supply plus eight LDOs with table-based voltages.
- Dependencies/integration: uses regmap with custom bus ops, gpiochip, regulator notifiers, DT booleans `"richtek,oc-shutdown-all"` and `"richtek,pgb-shutdown-all"`, and an optional `"enable"` GPIO. IRQ handler reads 3-byte event blocks and notifies per-LDO over-current/fail events.
- Risks: custom SMBus framing is subtle, including address translation and CRC verification; failures here break all register traffic. Probe performs a software reset after validating vendor info, so any preconfigured state is discarded.
- Study notes: `rt5133_gpio_direction_output()` and `rt5133_gpio_set()` both program `RT5133_REG_GPIO_CTRL`, while `gpio_output_flag` is only software-maintained; the GPIO `get()` path does not read hardware state.
