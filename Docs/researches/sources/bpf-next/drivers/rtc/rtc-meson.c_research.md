# Research: sources/bpf-next/drivers/rtc/rtc-meson.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-meson.c`
- Purpose: Full RTC driver for Meson6/8 internal RTC, including custom serial front-end bit-banging, main counter access, and 16-byte battery-backed NVMEM.
- Important symbols/configuration: two regmaps (`peripheral` AHB frontend and `serial` RTC backend), serial bus helpers (`meson_rtc_send_bits`, `meson_rtc_get_bus`, `meson_rtc_serial_bus_reg_*`), RTC counter register `RTC_COUNTER`, persistent regmem window `RTC_REGMEM_0..3`, static analog bias programming via `MESON_STATIC_DEFAULT`.
- Dependencies/integration: platform MMIO, reset controller, `vdd` regulator, regmap custom bus, RTC core, nvmem provider, OF compatibles for Meson6/8 variants.
- Risks/study notes: bus access may reset the RTC block if `S_READY` never asserts; probe refuses to bind if counter read fails after setup; regulator is enabled in probe but only explicitly disabled on probe failure, relying on devm/lifecycle assumptions otherwise.
