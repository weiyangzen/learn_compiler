# Research: sources/bpf-next/drivers/thermal/imx91_thermal.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/imx91_thermal.c`
- Purpose: i.MX91 TMU driver with periodic measurement, threshold interrupt support, runtime PM, and trim loading from nvmem.
- Key symbols: `imx91_tmu_set_trips()` programs comparator 1 from thermal framework high trip; `imx91_tmu_alarm_irq/_thread()` clear/disable interrupt then defer `thermal_zone_device_update()`; `imx91_tmu_change_mode()` couples zone enable/disable to runtime PM and start/stop bits.
- Dependencies/integration: MMIO register block with set/clear/toggle windows, nvmem cells `trim1/trim2`, clock, IRQ, runtime PM, `devm_thermal_of_zone_register()`, hwmon sysfs.
- Risks/study notes: `set_trips()` rejects `high >= 125000` but ignores `low`; default trim constants are used when fuses are absent/zero; initialization assumes a 4 MHz conversion clock and fails if divider exceeds hardware max.
