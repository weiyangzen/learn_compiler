# Research: sources/bpf-next/drivers/rtc/rtc-au1xxx.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-au1xxx.c`
- Purpose: RTC wrapper around Alchemy Au1xxx TOY counter 0, assuming boot code already set up the 32.768 kHz source.
- Important symbols: `au1xtoy_rtc_read_time`, `au1xtoy_rtc_set_time`, probe logic checking `SYS_CNTRL_E0 | SYS_CNTRL_32S`.
- Dependencies/config: uses Alchemy SoC system register accessors, no alarms, and no DT-specific logic in visible code.
- Integration role: validates counter availability, ensures trim is set for 1 Hz, waits for hardware access windows, then registers a simple time-only RTC device.
- Risks/study notes: the driver relies on external initialization and can block for long periods waiting on hardware (`set_time` notes up to 6 seconds, trim access loop can also stall). No capability beyond read/set time is exposed.
