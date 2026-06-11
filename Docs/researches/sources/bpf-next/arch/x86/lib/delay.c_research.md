# Research: sources/bpf-next/arch/x86/lib/delay.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/delay.c`
Implements x86 busy-wait delay infrastructure with pluggable backends selected during boot: loop-based (`delay_loop`), TSC-based (`delay_tsc`), and halt-based via Intel `TPAUSE` or AMD `MWAITX`. Important public APIs are `use_tsc_delay()`, `use_tpause_delay()`, `use_mwaitx_delay()`, `read_current_timer()`, `__delay()`, `__const_udelay()`, `__udelay()`, and `__ndelay()`. Dependencies include preemption control, TSC reads, CPU migration handling, and optional SMP helpers. Risks/study notes: the TSC path intentionally tolerates migration by rebasing elapsed cycles, while the halt-based backends may return early and are wrapped by `delay_halt()` to ensure total wait time.
