# Research: sources/bpf-next/drivers/rtc/rtc-omap.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-omap.c`
- Purpose: Full-featured TI OMAP/AM33xx/DA8xx RTC driver with alarm, 1 Hz update events, scratch NVMEM, external wake pinctrl, and PMIC-assisted poweroff.
- Important symbols: large register map `OMAP_RTC_*`, device-type vtable `struct omap_rtc_device_type`, `rtc_wait_not_busy()`, BCD helpers `tm2bcd()`/`bcd2tm()`, global `omap_rtc_power_off_rtc`.
- Dependencies/integration: platform driver with OF/platform IDs, optional external or internal clock, runtime PM, two IRQs, pinctrl registration, NVMEM registration, optional system-power-controller usage.
- Risks: relies on RTC core serialization plus short local-IRQ-disabled windows rather than a driver-local lock; alarm hardware does exact field matching and does not support “don’t care” semantics; global `pm_power_off` takeover is conditional and shared stateful behavior.
- Study notes: AM3352/DA830 use kick registers for write unlock; `omap_rtc_power_off_program()` uses `ALARM2` plus PMIC registers to power off via RTC-generated PMIC signals.
