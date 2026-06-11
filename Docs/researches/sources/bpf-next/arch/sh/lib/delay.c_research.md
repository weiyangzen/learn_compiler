# Research: sources/bpf-next/arch/sh/lib/delay.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/lib/delay.c`
- Purpose: busy-wait delay loop calibration helpers.
- Important symbols: `__delay()` contains an 8-byte alignment workaround for ST40-300 timing; `__const_udelay()` scales by `loops_per_jiffy`; `__udelay()` and `__ndelay()` provide public time-unit wrappers.
- Dependencies/integration: generic delay API, per-CPU `cpu_data[].loops_per_jiffy`.
- Risks/study notes: timing depends on inline asm and CPU quirks; the alignment comment is hardware-specific and easy to lose in refactors.
