# Research: sources/bpf-next/kernel/time/ntp_internal.h

Source group: `group-003938-a1211d7015fb`
Grouped report: `Docs/researches/groups/group-003938-a1211d7015fb_research.md`

## `sources/bpf-next/kernel/time/ntp_internal.h`
- Purpose: internal header for NTP/timekeeping linkage.
- Important symbols/config:
  - Declares the internal NTP API used by timekeeping and related code: init/clear, tick length, leap queries, second overflow, `ntp_adjtimex()`, `__hardpps()`.
  - Conditionally exposes `ntp_notify_cmos_timer()` or a stub depending on RTC/CMOS sync config.
- Dependencies/integration:
  - Used by timekeeping-side code in this subsystem, not a user ABI header.
- Risks/study notes:
  - The header cleanly marks which NTP routines are optional behind RTC sync configs.
