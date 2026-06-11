# Research: sources/bpf-next/drivers/thermal/broadcom/bcm2835_thermal.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/broadcom/bcm2835_thermal.c`
- Purpose: Raspberry Pi/Broadcom BCM2835-family thermal driver, normally reading firmware-configured hardware but able to program the block if disabled.
- Important symbols: TSENS control/status registers, `bcm2835_thermal_adc2temp()/temp2adc()`, `bcm2835_thermal_get_temp()`, optional debugfs register dump, OF matches for BCM2835/2836/2837.
- Dependencies/integration: needs an MMIO region and enabled clock, registers as an OF thermal zone, and explicitly adds hwmon sysfs; debugfs is used for raw register inspection.
- Risks/study notes: hardware initialization path only uses the critical trip temperature when the block was previously disabled, so broader trip support is not configured here; clock-rate warnings are advisory rather than fatal; debugfs teardown is manual in `.remove()`.
