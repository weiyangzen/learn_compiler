# Research: sources/bpf-next/drivers/rtc/rtc-loongson.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-loongson.c`
- Purpose: Loongson RTC driver for TOY-based hardware, with alarm/wakeup support and per-SoC workarounds for broken control/alarm blocks.
- Important symbols/configuration: `struct loongson_rtc_config` selects `pm_offset` and workaround flags; `fix_year` compensates for 6-bit alarm year hardware bug; `loongson_rtc_alarm_setting()` disables alarm feature when unsupported; OF and ACPI match tables map to config structs.
- Dependencies/integration: platform/MMIO via regmap, RTC core, optional ACPI fixed-event handler, PM-domain registers at `pm_base` for wake enable/status, and wakeup-capable IRQs.
- Risks/study notes: `fix_year` is derived in `read_time`, so alarm year interpretation depends on time having been read/set in current era; LS1C/LS2K0300 disable alarm feature entirely; control register accesses are skipped on workaround platforms to avoid hangs.
