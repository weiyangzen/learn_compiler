# Research: sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-sys-off-wakeup.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-sys-off-wakeup.c`
- Purpose: maps MCU restart/poweroff/wakeup capabilities onto Linux sys-off handlers and RTC alarm semantics.
- Important symbols: `omnia_get_uptime_wakeup()` fetches uptime and wakeup target; RTC ops implement relative-time alarm storage via MCU uptime; `omnia_power_off()` builds a magic/CRC-protected poweroff command; `front_button_poweron` sysfs knob controls whether front button can repower the box after shutdown.
- Dependencies/config: sys_off API, RTC framework, CRC32, reboot mode.
- Integration role: gives the MCU control over board-level reset/power-off behavior and user-visible wake scheduling.
- Risks: RTC is not real wall-clock time, only MCU-uptime-based; poweroff command uses mixed endian handling because CRC unit expects big-endian polynomial input; stored `rtc_alarm` remains in driver state when alarm is disabled.
- Study notes: this is a semantic adapter, not a conventional RTC driver; `RTC_FEATURE_ALARM_WAKEUP_ONLY` documents that explicitly.
