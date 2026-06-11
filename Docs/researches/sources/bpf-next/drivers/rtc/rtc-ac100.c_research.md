# Research: sources/bpf-next/drivers/rtc/rtc-ac100.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ac100.c`
- Purpose: X-Powers AC100 RTC driver plus clock-provider support for the RTC 32 kHz source and three derived clock outputs.
- Important symbols: `ac100_rtc_dev`; `ac100_clkout` and `ac100_clkout_ops`; `ac100_rtc_register_clks`; time/alarm ops; `ac100_rtc_irq`.
- Dependencies/config: depends on regmap, clk framework, platform IRQ, and DT clock parent/output naming.
- Integration role: acts both as RTC provider and clock provider. Probe forces 24-hour mode, clears/disables pending alarms, registers clock outputs, then registers the RTC.
- Risks/study notes: clock code is substantial and partially independent from RTC logic. Year handling is limited to `1970..2069`. Alarm writes set enable flags per field and then call `alarm_irq_enable`, so alarm state lives partly in field bits and partly in interrupt-enable state.
