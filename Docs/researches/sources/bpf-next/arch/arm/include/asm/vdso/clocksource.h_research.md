# Research: sources/bpf-next/arch/arm/include/asm/vdso/clocksource.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/vdso/clocksource.h`
Purpose: advertises ARM VDSO-supported clock modes. Key symbols/config: `VDSO_ARCH_CLOCKMODES` -> `VDSO_CLOCKMODE_ARCHTIMER`. Dependencies/integration: consumed by generic VDSO time code generation. Risks/study notes: only arch timer is exposed here.
