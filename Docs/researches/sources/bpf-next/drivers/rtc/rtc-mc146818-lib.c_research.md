# Research: sources/bpf-next/drivers/rtc/rtc-mc146818-lib.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-mc146818-lib.c`
- Purpose: Shared library code for MC146818-compatible CMOS RTCs, exporting safe read/write helpers that avoid update-in-progress windows.
- Important symbols/configuration: `mc146818_avoid_UIP()` retries while `RTC_UIP` is clear and seconds remain stable; exported APIs `mc146818_does_rtc_work()`, `mc146818_get_time()`, `mc146818_set_time()`; ACPI century handling and AMD register-A quirk helper.
- Dependencies/integration: global `rtc_lock`, CMOS read/write macros, optional ACPI FADT century byte, architecture-specific DECstation year handling.
- Risks/study notes: callback in `mc146818_avoid_UIP()` may run more than once; read path warns if acquisition takes about 100ms; write path toggles divider/reset behavior differently on AMD/Hygon; code explicitly supports both BCD and binary mode.
