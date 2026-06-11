# Research: sources/bpf-next/arch/x86/include/asm/clocksource.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/clocksource.h`
- Purpose: x86 additions around vDSO-visible clocksource selection tracking.
- Important symbols: global `vclocks_used`, `vclock_was_used()`, `vclocks_set_used()`.
- Dependencies/integration: includes `asm/vdso/clocksource.h`; used to record which virtual clocks have been exposed/consumed.
- Risks/study notes: uses plain `READ_ONCE/WRITE_ONCE` bitmask accumulation, not atomic RMW.
