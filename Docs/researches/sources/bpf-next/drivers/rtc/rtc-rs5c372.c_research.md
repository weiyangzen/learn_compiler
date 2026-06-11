# Research: sources/bpf-next/drivers/rtc/rtc-rs5c372.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rs5c372.c`
Multi-variant I2C RTC driver for Ricoh `r2025sd`, `r2221tl`, `rs5c372[a|b]`, and `rv5c38[67]`, centered on `struct rs5c372`, register/bit definitions, and `rtc_class_ops` for time, alarm, trim, offset, and voltage-loss ioctls. The main integration points are `rs5c_get_regs()` (raw I2C vs SMBus read path selection), 12h/24h conversion helpers, oscillator recovery in `rs5c_oscillator_setup()`, optional proc/sysfs trim exposure, and probe-time type selection via I2C/DT match tables. Visible risks: comments explicitly admit century-bit and `ALARM_A` assumptions, IRQ plumbing is unfinished (`has_irq` is never set and probe says `REVISIT`), and variant-specific XSTP semantics make validity handling easy to misread.
