# Research: sources/bpf-next/drivers/rtc/rtc-ds1302.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1302.c`
- Purpose: minimal SPI driver for DS1302, supporting burst read/write of clock registers only.
- Important symbols/config: control register write-enable/write-disable protocol, burst address `RTC_CLCK_BURST`, and strict SPI sanity checks in probe (`8-bit`, `<=2MHz`, no `SPI_CPHA`).
- Dependencies/integration/risk notes: SPI-only, no alarms/NVRAM/trickle charging despite register defines for some extras; probe sanity-checks the control register to detect chip presence without richer ID capability.
