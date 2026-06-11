# Research: sources/bpf-next/drivers/rtc/rtc-sunplus.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-sunplus.c`
- Purpose/integration: Sunplus SP7021 RTC driver with MMIO time/alarm registers, wake IRQ, and optional battery trickle charger programming from DT.
- Key symbols/deps: `sp_rtc_alarm_irq_enable()` writes combined mask/data words into `RTC_CTRL`, `sp_rtc_set_trickle_charger()` interprets `trickle-resistor-ohms` and `aux-voltage-chargeable` DT properties, probe manages clock/reset and keeps RTC alive across system reset; depends on clock, reset controller, IRQ, OF.
- Risks/study notes: `sp_rtc_set_trickle_charger(struct device dev)` takes `struct device` by value rather than pointer, which is atypical and worth double-checking; alarm enable is inferred from whether `RTC_ALARM_SET` is zero, not from a separate hardware status bit.
