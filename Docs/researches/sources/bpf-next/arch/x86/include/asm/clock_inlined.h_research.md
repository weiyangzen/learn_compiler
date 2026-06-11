# Research: sources/bpf-next/arch/x86/include/asm/clock_inlined.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/clock_inlined.h`
- Purpose: arch-specific inlined clocksource/clockevent operations.
- Important symbols: `arch_inlined_clocksource_read()` returning `rdtsc_ordered()`, `arch_inlined_clockevent_set_next_coupled()` writing `MSR_IA32_TSC_DEADLINE`.
- Dependencies/integration: plugs into generic timekeeping/clockevent code for TSC-backed sources.
- Risks/study notes: assumes TSC ordering and TSC-deadline timer semantics; no fallback logic here.
