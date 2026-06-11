# Research: sources/bpf-next/drivers/mfd/da9063-core.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/da9063-core.c`
- Purpose: DA9063/DA9063L PMIC core that clears fault logs, initializes IRQs, and instantiates common plus type-specific child devices.
- Important symbols/config: `da9063_common_devs[]` always adds regulators, LEDs, watchdog, hwmon, onkey, vibration; `da9063_devs[]` adds RTC only for `PMIC_TYPE_DA9063`.
- Dependencies/integration: depends on `da9063_irq_init()` and on `da9063->type` being established by the transport layer before `da9063_device_init()`.
- Risks: if `da9063_irq_init()` fails after fault-log clearing, the device is partially touched but not registered; core assumes IRQ is mandatory and propagates failure.
- Study notes: this file is intentionally thin because transport/variant selection lives in `da9063-i2c.c` and IRQ topology in `da9063-irq.c`.
