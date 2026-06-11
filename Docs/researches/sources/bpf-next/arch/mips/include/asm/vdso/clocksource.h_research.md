# Research: sources/bpf-next/arch/mips/include/asm/vdso/clocksource.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/vdso/clocksource.h`
- Declares the MIPS VDSO clock modes exported to generic VDSO time code.
- Modes listed are `VDSO_CLOCKMODE_R4K` and `VDSO_CLOCKMODE_GIC`.
- Study note: tiny config surface, but it constrains which counters userspace fastpaths may consume.
