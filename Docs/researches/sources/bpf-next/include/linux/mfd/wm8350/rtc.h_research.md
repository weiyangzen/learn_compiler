# Research: sources/bpf-next/include/linux/mfd/wm8350/rtc.h

Source group: `group-003782-607965c07fc6`
Grouped report: `Docs/researches/groups/group-003782-607965c07fc6_research.md`

## `sources/bpf-next/include/linux/mfd/wm8350/rtc.h`
- Purpose: RTC/alarm register map, bit definitions, encoded values, IRQ IDs, and child state for WM8350 RTC support.
- Important symbols: RTC/alarm register addresses, masks/shifts for seconds/minutes/hours/day/date/month/year, time-control flags (`WM8350_RTC_BCD`, `WM8350_RTC_12HR`, `WM8350_RTC_SET`, `WM8350_RTC_ALMSET`, periodic/tick fields), tick-control bits, IRQ IDs (`WM8350_IRQ_RTC_PER`, `SEC`, `ALM`), and `struct wm8350_rtc`.
- Important configuration: supports BCD vs binary mode, 12h vs 24h, DST, separate set/run bits for clock and alarm, periodic interrupt selection, and digital square-wave output frequency.
- Dependencies/integration: includes `<linux/platform_device.h>` and uses `struct rtc_device *` inside `struct wm8350_rtc`; the child struct is embedded in the WM8350 core state.
- Risks: several “don’t care” alarm values are expressed as `-1`, which is a software convention, not a hardware bit pattern; code must translate that sentinel explicitly. Month/day constants are provided both as ordinal values and BCD values, so the selected time mode matters.
- Study notes: this header exposes a richer RTC control model than just timekeeping; the `RTC_SET`/`ALMSET` and status bits are worth checking first when debugging suspend/resume or alarm programming behavior.
