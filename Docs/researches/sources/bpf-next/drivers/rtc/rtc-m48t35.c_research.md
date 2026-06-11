# Research: sources/bpf-next/drivers/rtc/rtc-m48t35.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-m48t35.c`
- Purpose: Platform MMIO driver for M48T35 Timekeeper RAM RTC block.
- Important symbols/configuration: memory-mapped register layout differs for `CONFIG_SGI_IP27`; read/write gating uses control bits `M48T35_RTC_READ` and `M48T35_RTC_SET`.
- Dependencies/integration: platform memory resource, RTC core, BCD conversion helpers.
- Risks/study notes: year encoding is 1970-relative and limited to visible range checks (`1970..2139` effectively, then tightened by `yrs > 169`); weekday/yday are intentionally ignored on read because hardware weekday is only reliable after initialization.
