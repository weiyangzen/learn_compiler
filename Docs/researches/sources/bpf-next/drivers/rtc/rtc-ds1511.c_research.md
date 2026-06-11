# Research: sources/bpf-next/drivers/rtc/rtc-ds1511.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1511.c`
Purpose: platform/MMIO RTC driver for Dallas DS1511 with alarm support and battery-backed NVRAM exposure via `devm_rtc_nvmem_register()`. Important symbols: register map `DS1511_*`, global accessors `rtc_read()/rtc_write()`, time paths `ds1511_rtc_read_time()/set_time()`, alarm paths `ds1511_rtc_{set,read}_alarm()`, and probe-time chip bring-up in `ds1511_rtc_probe()`. Dependencies/integration: Linux RTC core, platform resources, shared IRQ handling, and nvmem. Risks/study notes: the driver uses global `ds1511_base` and `ds1511_lock`, so multiple instances would alias each other; `ds1511_rtc_alarm_enable()` only ever ORs `DS1511_TIE`, so disable requests do not clear the bit; NVRAM callbacks ignore `priv` and also rely on the global base.
