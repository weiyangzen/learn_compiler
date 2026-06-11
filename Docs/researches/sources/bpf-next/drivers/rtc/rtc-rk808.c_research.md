# Research: sources/bpf-next/drivers/rtc/rtc-rk808.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rk808.c`
- Purpose: RTC driver for Rockchip PMICs (`RK808` family and `RK817`-style variants), with time/alarm and a Rockchip-specific calendar translation workaround.
- Important symbols/config: `struct rk_rtc_compat_reg` abstracts register layout differences; `rockchip_to_gregorian()` / `gregorian_to_rockchip()` implement the “November has 31 days” hardware calendar correction anchored to `2016-01-01`.
- Dependencies: parent `rk808` MFD regmap/variant, platform IRQ, RTC core.
- Integration role: `probe()` selects the correct register map based on PMIC variant, enables shadowed-time reads, clears status, requests the alarm IRQ, and registers the RTC.
- Risks: calendar conversion is driver-defined and must match all other software touching the same RTC; mismatched firmware/userspace assumptions will create silent date skew. `rk808_rtc_set_time()` and `rk808_rtc_setalarm()` mutate the supplied `rtc_time` structs during Gregorian/Rockchip conversion.
- Study notes: the most distinctive part of this file is not bus glue but the calendar translation layer. Alarm enable is a simple bit in the interrupt register; the IRQ handler just clears status and reports `RTC_AF`.
