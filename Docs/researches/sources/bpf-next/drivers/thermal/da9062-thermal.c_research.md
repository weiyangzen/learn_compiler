# Research: sources/bpf-next/drivers/thermal/da9062-thermal.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/da9062-thermal.c`
- Purpose: PMIC junction-temperature driver for DA9062/DA9061 that converts a one-shot overtemperature IRQ into periodic thermal polling until the condition clears.
- Important symbols: polling bounds/defaults, `struct da9062_thermal`, delayed work `da9062_thermal_poll_on()`, IRQ handler `da9062_thermal_irq_handler()`, one HOT trip at `125C`, `thermal_zone_device_register_with_trips()`.
- Dependencies/integration: depends on the DA9062 MFD core/regmap, a named platform IRQ `"THERMAL"`, workqueues, and the thermal core.
- Risks/study notes: exposed temperature is binary in practice here: `0` or `125000` mC, not a continuous sensor reading; `pp_tmp` is a global static, so probe-time DT override is shared across all instances; IRQ is disabled during the hot period and re-enabled only after polling observes recovery.
