# Research: sources/bpf-next/arch/x86/kernel/time.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/time.c`
- Purpose: minimal x86 timer-init glue for legacy PIT/HPET paths, late TSC init, and VDSO clocksource sanity checks.
- Important symbols/config: `hpet_time_init()`, `time_init()`, `clocksource_arch_init()`, `profile_pc()`.
- Dependencies: IRQ 0 registration, HPET/PIT init helpers, `x86_init.irqs` mode selection, `tsc_init()`, WAITPKG delay optimization.
- Integration role: defers final timer setup to a late init stage where ioremap is available and validates whether a clocksource can back VDSO.
- Risks/study notes: VDSO support is disabled if a clocksource exposes anything other than a 64-bit mask; legacy timer IRQ is requested unconditionally because HPET legacy replacement also uses it.
