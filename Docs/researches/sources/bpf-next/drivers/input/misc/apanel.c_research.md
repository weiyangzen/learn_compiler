# Research: sources/bpf-next/drivers/input/misc/apanel.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/apanel.c`
- Purpose: Fujitsu Lifebook application/CD-panel button driver with optional mail LED support.
- Important symbols: BIOS-scanned `device_chip[]`, polling callback `apanel_poll()`, `mail_led_set()`, and boot-time `apanel_init()` ROM signature scan for `"FJKEYINF"`.
- Dependencies: SMBus I2C access, input polling, LED class, platform BIOS layout in ROM.
- Integration role: discovers panel capabilities from BIOS tables, binds an I2C client driver, polls latched button state, and exposes a blue mail LED if present.
- Risks: only one SMBus slave address is supported; global `device_chip[]` makes capability state process-wide rather than per-device; button latency is bounded by a 1000 ms default poll interval.
- Study notes: unusually, hardware discovery is done by raw ROM scanning before the I2C driver is added.
