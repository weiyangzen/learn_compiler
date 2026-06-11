# Research: sources/bpf-next/drivers/rtc/rtc-ds1390.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds1390.c`
- Purpose: minimal SPI driver for DS1390/93/94 family, exposing only time read/write plus DT trickle-charge initialization.
- Important symbols/config: one-byte register reads via `ds1390_get_reg()`, 7-byte sequential time transfer, month-century packing in `DS1390_REG_MONTH_CENT`, and DT properties `trickle-resistor-ohms` / `trickle-diode-disable`.
- Dependencies/integration/risk notes: SPI mode 3, RTC core, optional OF; no alarm/IRQ support despite alarm/control register definitions; driver is intentionally thin, so chip extra features are left unused and would require substantial extension work.
