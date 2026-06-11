# Research: sources/bpf-next/arch/s390/kernel/idle.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/idle.c`
Purpose: provides s390 idle entry/accounting and exports per-CPU idle counters via sysfs.

Important symbols/configuration: per-CPU `s390_idle`; `arch_cpu_idle()` loads a wait PSW and records entry timestamps/counters; `account_idle_time_irq()` converts time spent in enabled wait into scheduler idle accounting; sysfs attributes `idle_count` and `idle_time_us`.

Dependencies: lowcore timing fields (`int_clock`), TOD/cpu timer helpers, MT diagnostic counter snapshot via `stcctm(MT_DIAG, ...)`, generic idle accounting (`account_idle_time`), CPU flags `CIF_NOHZ_DELAY`/`CIF_ENABLED_WAIT`.

Integration role: interrupt handlers call `account_idle_time_irq()` after waking from idle; generic arch idle hooks delegate here; sysfs reads use `dev->id` to index the CPU-local structure.

Risks: `idle_time_us` reports `idle_time >> 12`, so units depend on s390 timebase conversion rather than direct microseconds in storage; correctness depends on interrupt paths clearing/testing `CIF_ENABLED_WAIT` consistently.

Study notes: this file is intentionally minimal; the interesting coupling is with `irq.c`’s `do_io_irq()`/`do_ext_irq()` idle-exit path.
