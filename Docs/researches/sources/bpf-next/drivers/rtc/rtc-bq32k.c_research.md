# Research: sources/bpf-next/drivers/rtc/rtc-bq32k.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-bq32k.c`
- Purpose: TI BQ32000 I2C RTC driver; implements `read_time`/`set_time`, probe-time oscillator recovery, DT-based trickle-charge setup, and a sysfs control for trickle-charge FET bypass.
- Important symbols/config: raw register helpers `bq32k_read()`/`bq32k_write()`, BCD-packed `struct bq32k_regs`, oscillator flags `BQ32K_STOP`/`BQ32K_OF`, century handling via `BQ32K_CENT`/`BQ32K_CENT_EN`, DT properties `trickle-resistor-ohms` and `trickle-diode-disable`, sysfs attr `trickle_charge_bypass`.
- Dependencies/integration/risk notes: uses Linux I2C + RTC class + OF + sysfs; `probe()` warns on oscillator failure and silently ignores `trickle_charger_of_init()` errors; `bq32k_write()` uses fixed `MAX_LEN` scratch space sized for current call sites, so future wider writes would need care.
