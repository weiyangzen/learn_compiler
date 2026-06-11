# Research: sources/bpf-next/drivers/regulator/pf0900-regulator.c

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/pf0900-regulator.c`
- Purpose: I2C/regmap regulator driver for NXP PF0900 PMIC, registering 5 bucks, 3 LDOs, and `vaon`, plus threaded IRQ-based fault notification.
- Important symbols: `struct pf0900_regulator_desc` extends `regulator_desc` with suspend state fields; `pf0900_regulators[]` is the full regulator catalog; `crc8_j1850()`, `pf0900_regmap_read()`, and `pf0900_regmap_write()` implement optional SMBus CRC framing via DT property `nxp,i2c-crc-enable`.
- Dependencies/integration: relies on Linux regulator core, regmap custom bus ops, I2C SMBus byte/word access, OF matching (`nxp,pf0900`), and regulator notifier chains from `pf0900_irq_handler()`.
- Configuration behavior: bucks expose run/standby voltages, ramp delay table, and suspend enable/disable hooks; probe unmasks UV/OV/ILIM interrupts and validates `DEV_ID`/`DEV_FAM`.
- Risks: `pf0900_regulators[]` is `static const`, but `pf0900_set_suspend_voltage()` writes `suspend_voltage_cache` through cast-away const driver data, which is a real correctness risk if the array lands in read-only memory. Also the regmap marks the whole register range volatile, effectively disabling useful caching.
- Study notes: this file is a good example of custom regmap transport layered under otherwise standard regulator ops; fault handling is per-status-register, not per-regulator IRQ domain.
