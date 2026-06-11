# Research: sources/bpf-next/drivers/input/misc/tps65218-pwrbutton.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/tps65218-pwrbutton.c`
Shared driver for TPS65217 and TPS65218 power buttons, parameterized by `struct tps6521x_data` from OF match data. `tps6521x_pb_irq()` reads the PMIC status register through parent `regmap`, emits `KEY_POWER`, and generates wakeups on asserted state; probe binds one threaded IRQ with both-edge triggers. Dependencies are TPS65217/TPS65218 register definitions, OF matching, parent regmap, and platform IRQ. Integration is a typical PMIC child-input driver; study risk is that runtime matching is OF-only in probe even though a `platform_device_id` table exists.
