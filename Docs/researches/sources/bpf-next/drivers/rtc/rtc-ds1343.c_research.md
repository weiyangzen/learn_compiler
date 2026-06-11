# Research: sources/bpf-next/drivers/rtc/rtc-ds1343.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1343.c`
- Purpose: SPI RTC driver for DS1343/DS1344 with time, alarm0 IRQ, NVRAM, and sysfs controls for glitch filter and trickle charger reporting.
- Important symbols/config: regmap-backed access with write-flag mask, sysfs attrs `glitch_filter` and `trickle_charger`, NVRAM at `0x20`, alarm0-only support, and threaded IRQ handler `ds1343_thread()`.
- Dependencies/integration/risk notes: integrates SPI, regmap, RTC, NVMEM, PM wake IRQ, and sysfs; probe forces mode 3 and inverts chip-select polarity expectation; alarm support is disabled when no IRQ is available, and probe proactively clears `OSF/IRQF*` plus disables both alarms.
