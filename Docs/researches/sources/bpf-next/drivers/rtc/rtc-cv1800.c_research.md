# Research: sources/bpf-next/drivers/rtc/rtc-cv1800.c

Source group: `group-003143-e5a7a9f0c673`
Grouped report: `Docs/researches/groups/group-003143-e5a7a9f0c673_research.md`

## `sources/bpf-next/drivers/rtc/rtc-cv1800.c`
- Purpose: Sophgo CV1800 RTC driver on top of a parent syscon/regmap, with simple second-counter timekeeping and alarm IRQ support.
- Important symbols/config: registers for second counter, alarm, and backup-domain macro mirror; `cv1800_rtc_enabled()` keys off `SEC_PULSE_GEN` and `SEL_SEC_PULSE`; `set_time()` writes both live counter and `MACRO_RG_SET_T`.
- Dependencies/integration/risk notes: uses `device_node_to_regmap()` on parent OF node, a parent-owned `"rtc"` clock, platform IRQ, and RTC core; alarm/time storage is effectively 32-bit seconds (`range_max = U32_MAX`); no explicit pending-bit handling beyond disabling the alarm in the IRQ handler.
