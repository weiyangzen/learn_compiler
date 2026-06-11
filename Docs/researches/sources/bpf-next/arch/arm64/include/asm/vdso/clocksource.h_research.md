# Research: sources/bpf-next/arch/arm64/include/asm/vdso/clocksource.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/vdso/clocksource.h`
Purpose: declares arm64-supported vDSO clock modes.

Important symbols/configuration: `VDSO_ARCH_CLOCKMODES` includes `VDSO_CLOCKMODE_ARCHTIMER` for 32/64-bit tasks and `VDSO_CLOCKMODE_ARCHTIMER_NOCOMPAT` for 64-bit only.

Dependencies/integration: included by generic vDSO timekeeping code.

Risks/study notes: ordering feeds shared enum expansion; changing it affects vDSO/kernel agreement.
