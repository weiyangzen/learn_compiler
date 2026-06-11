# Research: sources/bpf-next/drivers/rtc/proc.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/proc.c`
- Purpose: `/proc/driver/rtc` presentation layer for the RTC selected as HCTOSYS or default `rtc0`.
- Important symbols: `is_rtc_hctosys`, `rtc_proc_show`, `rtc_proc_add_device`, `rtc_proc_del_device`.
- Dependencies/config: gated by `CONFIG_RTC_HCTOSYS_DEVICE` for name matching; uses `seq_file`, procfs, and the RTC core hook `ops->proc`.
- Integration role: exposes current time, alarm state, UIE/PIE enablement, frequencies, and optional driver-specific proc output via `ops->proc`.
- Risks/study notes: only one RTC gets the fixed proc entry `driver/rtc`. Output depends on `rtc_read_alarm()`, which in the core may reflect the software alarm timer rather than raw hardware registers.
