# Research: sources/bpf-next/arch/powerpc/platforms/chrp/time.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/chrp/time.c`
Purpose: CHRP RTC access layer, with OF-discovered I/O ports and MC146818-compatible register handling.

Important symbols/configuration: `chrp_time_init()` optionally remaps RTC/NVRAM address ports from DT, `chrp_cmos_clock_read/write()`, and `chrp_get_rtc_time()/chrp_set_rtc_time()` with BCD conversion and `rtc_lock`.

Dependencies: RTC register definitions, OF address lookup, port I/O, generic RTC lock.

Integration role: backs `ppc_md` RTC hooks for CHRP, using either legacy port constants or OF-provided addresses.

Risks: only handles year as 0-99 with Y2K-style `+100` for `<70`. Assumes MC146818 register semantics even for compatible alternatives.

Study notes: clock write ordering comment is important: DS12887 compatibility depends on exact control/freq release order.
