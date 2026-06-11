# Research: sources/bpf-next/kernel/time/ntp.c

Source group: `group-003938-a1211d7015fb`
Grouped report: `Docs/researches/groups/group-003938-a1211d7015fb_research.md`

## `sources/bpf-next/kernel/time/ntp.c`
- Purpose: kernel NTP discipline engine: PLL/FLL state, leap seconds, PPS integration, `adjtimex`, and periodic RTC synchronization.
- Important symbols/config:
  - Core state container: `struct ntp_data tk_ntp_data[TIMEKEEPERS_MAX]`.
  - Exported/shared interfaces: `ntp_clear()`, `ntp_tick_length()`, `ntp_get_next_leap()`, `second_overflow()`, `ntp_adjtimex()`, `__hardpps()`, `ntp_init()`.
  - Boot param: `ntp_tick_adj=`.
  - `CONFIG_NTP_PPS`: PPS phase/frequency calibration, jitter/wander/error state, `STA_PPS*` handling, `__hardpps()`.
  - `CONFIG_GENERIC_CMOS_UPDATE` / `CONFIG_RTC_SYSTOHC`: 11-minute RTC sync via `sync_hrtimer` + freezable workqueue.
- Dependencies/integration:
  - Consumed by timekeeping core for tick-length updates and second-overflow processing.
  - Uses hrtimer for RTC sync scheduling, RTC class/legacy CMOS hooks for hardware clock updates, and audit hooks in `ntp_adjtimex()`.
- Risks/study notes:
  - `ntp_update_frequency()` and `second_overflow()` are the core state-advance routines: they convert NTP status into per-tick nanosecond adjustments.
  - Leap second state machine is explicit (`TIME_OK`, `TIME_INS`, `TIME_DEL`, `TIME_OOP`, `TIME_WAIT`) and only `TIMEKEEPER_CORE` exposes next-leap timing.
  - `adjtimex` mixes readback and mutation; `ADJ_ADJTIME` is handled separately from PLL/FLL updates.
  - PPS code separately disciplines phase (`REALTIME`) and frequency (`MONOTONIC_RAW`) and can directly override `time_freq`.
