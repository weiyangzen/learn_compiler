# Research: sources/bpf-next/include/vdso/clocksource.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/clocksource.h`
Purpose: vDSO clock-mode enum and architecture extension point. Integration hinges on `CONFIG_GENERIC_GETTIMEOFDAY` and optional `asm/vdso/clocksource.h`; `VDSO_CLOCKMODE_TIMENS` is a sentinel for time-namespace slow paths.
