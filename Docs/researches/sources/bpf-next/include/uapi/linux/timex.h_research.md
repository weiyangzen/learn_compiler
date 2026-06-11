# Research: sources/bpf-next/include/uapi/linux/timex.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/timex.h`
Purpose: NTP/clock-discipline userspace ABI. Important symbols: legacy `struct timex`, y2038-safe `struct __kernel_timex`, adjustment mode bits `ADJ_*`, status bits `STA_*`, and clock state codes `TIME_*`; depends on `<linux/time.h>`. Integration role: `adjtimex`/`clock_adjtime` consumers tune PLL/FLL behavior, leap seconds, and PPS discipline while reading clock status. Risks/study: this header mixes read/write vs read-only fields in one struct, exposes both old and new layouts, and many bit meanings are protocol- and daemon-sensitive.
