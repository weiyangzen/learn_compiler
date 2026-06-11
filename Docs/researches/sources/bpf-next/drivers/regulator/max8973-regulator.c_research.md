# Research: sources/bpf-next/drivers/regulator/max8973-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max8973-regulator.c`
- Purpose: regulator driver for MAX8973 and MAX77621 step-down converters, with optional external enable, GPIO-selected dual VOUT banks, programmable ramp/current-limit behavior, and MAX77621 thermal reporting.
- Important symbols/config: `find_voltage_set_register()` implements an LRU policy across `VOUT` and `VOUT_DVS` so GPIO-switched voltage banks can be reused; `max8973_init_dcdc()` translates many platform/DT flags into `CONTROL1/2`; DT parsing understands `maxim,*` feature booleans plus `junction-warn-millicelsius`.
- Dependencies/integration: I2C/regmap driver using optional `maxim,dvs` and `maxim,enable` GPIOs; MAX77621 path additionally registers a thermal zone and IRQ-driven updates from CHIPID1 status.
- Risks/study notes: LRU and mutable ops/descriptor setup make probe logic stateful and nontrivial; when no DVS GPIO exists the driver rewrites ops to plain regmap helpers and fixes `vsel_reg`, so behavior differs significantly by board wiring; external-enable mode for MAX8973 disables the hardware EN bit and relies on GPIO/regulator-core integration instead.
