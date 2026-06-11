# Research: sources/bpf-next/arch/powerpc/kernel/rtas-rtc.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/rtas-rtc.c`
- Purpose: wraps RTAS time-of-day services for boot-time clock read, runtime RTC read, and RTC write.
- Important symbols: `rtas_get_boot_time()` spins during early boot with `udelay()`; `rtas_get_rtc_time()` retries with `msleep()` unless in interrupt context; `rtas_set_rtc_time()` writes `RTAS_FN_SET_TIME_OF_DAY`.
- Dependencies: `rtas_call()`, `rtas_busy_delay_time()`, `get_tb()`, `tb_ticks_per_usec`, `mktime64()`, `in_interrupt()`, and `rtc_time`.
- Integration role: provides the arch RTC bridge used by timekeeping/boot code instead of exposing raw RTAS call patterns everywhere.
- Risks: timeout is fixed at 5 seconds; `rtas_set_rtc_time()` logs errors but always returns `0` unless it hit interrupt-context retry refusal, so callers do not get strong failure signaling; interrupt-context read returns zeroed `rtc_tm`.
- Study notes: contrast with `rtas_busy_delay()` in `rtas.c` to see why this file uses custom retry loops; boot path intentionally busy-waits before schedulers and timekeeping are fully available.
