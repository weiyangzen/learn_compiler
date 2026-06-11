# Research: sources/bpf-next/drivers/rtc/rtc-ds1307.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1307.c`
- Purpose: large multi-chip I2C RTC family driver covering DS1307/1337/1339/1340/1341/1388/3231, several ST/Microchip/Epson compatibles, plus optional hwmon, clocks, watchdog, trickle charging, NVRAM, and family-specific alarm handlers.
- Important symbols/config: `enum ds_type`, `struct chip_desc`, generic time ops `ds1307_get_time()`/`ds1307_set_time()`, family-specific alarm ops for DS1337/RX8130/MCP794xx, trickle setup helpers, optional M41Txx offset API, DS3231 clock-provider code, and DS1388 watchdog support.
- Dependencies/integration/risk notes: this file is effectively a framework around per-chip capability tables and per-family quirks; correctness depends on chip-specific oscillator-failure bits, century handling, IRQ ownership, and whether the device is used as an alarm wake source without a wired IRQ; it is the key study target for how the RTC subsystem accommodates many register-compatible-but-not-identical devices.
