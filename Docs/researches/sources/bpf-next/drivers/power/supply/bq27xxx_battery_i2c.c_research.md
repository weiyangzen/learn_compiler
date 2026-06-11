# Research: sources/bpf-next/drivers/power/supply/bq27xxx_battery_i2c.c

Source group: `group-003104-a096db48d8bb`
Grouped report: `Docs/researches/groups/group-003104-a096db48d8bb_research.md`

## `sources/bpf-next/drivers/power/supply/bq27xxx_battery_i2c.c`
- Purpose: I2C transport driver for the common BQ27xxx core, covering a large matrix of TI gauges via ID and OF match tables.
- Important symbols/config: `battery_id` IDA gives unique names like `<chip>-<n>`; bus ops implement 8/16-bit reads and writes plus bulk transfers; optional threaded IRQ directly triggers `bq27xxx_battery_update()`.
- Dependencies/integration: raw `i2c_transfer`, SMBus block reads, the shared `bq27xxx_battery_*` core functions, and exported PM ops from the core file.
- Integration role: probe allocates a transport `bq27xxx_device_info`, wires bus callbacks, calls `bq27xxx_battery_setup()`, schedules an extra delayed poll, and optionally attaches an IRQ.
- Risks/study notes: read path retries `-EBUSY` up to three times but write paths do not; IRQ registration is manual (`request_threaded_irq`) rather than devm-managed, so remove-path correctness matters; the driver depends on the common core for almost all policy and chip differentiation.
