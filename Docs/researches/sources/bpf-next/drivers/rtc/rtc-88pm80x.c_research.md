# Research: sources/bpf-next/drivers/rtc/rtc-88pm80x.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-88pm80x.c`
- Purpose: Marvell 88PM80x PMIC RTC driver using a base-offset plus read-only counter model and one alarm channel.
- Important symbols: `pm80x_rtc_info`; `pm80x_rtc_read_time`/`set_time`; `pm80x_rtc_read_alarm`/`set_alarm`; `rtc_next_alarm_time`; `rtc_update_handler`; `pm80x_rtc_ops`.
- Dependencies/config: depends on `regmap`, PM80x MFD APIs (`pm80x_request_irq`, `pm80x_free_irq`, suspend/resume helpers), and platform data or DT presence.
- Integration role: allocates/registers an RTC device, wires PMIC IRQs to `rtc_update_irq`, enables XO mode, and stores wakeup provenance in `rtc_dev->dev.platform_data`.
- Risks/study notes: most register IO ignores error returns from `regmap_raw_read/write` and `regmap_update_bits`. Alarm programming normalizes requested time to “next occurrence” based only on hour/min/sec, which matches hardware limits but discards absolute date intent.
