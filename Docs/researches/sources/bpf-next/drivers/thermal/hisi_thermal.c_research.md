# Research: sources/bpf-next/drivers/thermal/hisi_thermal.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/hisi_thermal.c`
- Purpose: HiSilicon SoC thermal driver covering at least hi6220 and hi3660 variants through an ops table.
- Key symbols: variant-specific register helpers and conversions (`hi6220_*`, `hi3660_*`); `struct hisi_thermal_ops`; `hisi_thermal_alarm_irq_thread()` clears alarm, reads temperature, logs, and triggers `thermal_zone_device_update()`.
- Dependencies/integration: platform MMIO + IRQ + optional clock; sensors are registered with `devm_thermal_of_zone_register()`, threshold comes from the first passive trip discovered by `thermal_zone_for_each_trip()`.
- Risks/study notes: `platform_get_irq(pdev, 0)` is reused for each sensor in the loop, so multi-sensor expansion would need care; only one passive trip is consumed as hardware threshold; resume re-enables sensors but does not re-toggle zone mode explicitly.
