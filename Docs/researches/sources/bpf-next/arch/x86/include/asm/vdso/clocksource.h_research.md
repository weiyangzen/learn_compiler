# Research: sources/bpf-next/arch/x86/include/asm/vdso/clocksource.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/vdso/clocksource.h`
Purpose: x86-specific vDSO clocksource capability declaration. Important symbols: `VDSO_ARCH_CLOCKMODES` adds `TSC`, `PVCLOCK`, and `HVCLOCK`; `HAVE_VDSO_CLOCKMODE_HVCLOCK` advertises Hyper-V support to generic vDSO time code. Dependencies/integration: consumed by generic vDSO clocksource logic to compile in x86-supported modes. Risk/study note: this file is purely configuration glue; actual correctness lives in the architecture read paths in `gettimeofday.h`.
