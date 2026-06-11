# Research: sources/bpf-next/kernel/time/Makefile

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/time/Makefile`
- Purpose: build manifest for `kernel/time/`, mapping config selections to object files.
- Important symbols/configuration: unconditional core objects (`time.o`, `timer.o`, `hrtimer.o`, etc.); `POSIX_TIMERS` selects real timers vs `posix-stubs.o`; config-gated objects for clockevents, broadcast, sched clock, nohz timer migration, VDSO namespace support, debug, watchdog tests, and `time_test.o`.
- Dependencies: directly mirrors many `Kconfig` symbols from the same directory, plus `CONFIG_TRACE_BRANCH_PROFILING` special-casing `sched_clock.o`.
- Integration role: concrete build stitching for the timer subsystem, including fallback stub selection when POSIX timers are disabled.
- Risks: object inclusion is highly config-sensitive; behavior can change from real implementation to stubs purely by config.
- Study notes: pair with `time/Kconfig` to understand which source files disappear or switch to stub behavior under different kernel builds.
