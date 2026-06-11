# Research: sources/bpf-next/arch/arm64/include/asm/vdso/compat_gettimeofday.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/vdso/compat_gettimeofday.h`
Purpose: compat vDSO syscall fallbacks and arch timer access for 32-bit tasks.

Important symbols/configuration: fallback stubs for `gettimeofday`, `clock_gettime{,32}`, `clock_getres{,32}` using `swi #0`; `__arch_get_hw_counter()` uses `mrrc p15` with surrounding `isb`; `__arch_get_vdso_u_time_data()` hides relocation-heavy access; `vdso_clocksource_ok()` accepts only `VDSO_CLOCKMODE_ARCHTIMER`.

Dependencies/integration: depends on compat syscall numbers, 32-bit time structs, vDSO time data, and compat barrier definitions.

Risks/study notes: strong emphasis on speculation barriers and relocation codegen. Only `ARCHTIMER` is accepted, so mode races force syscall fallback rather than trying alternate hardware counters.
