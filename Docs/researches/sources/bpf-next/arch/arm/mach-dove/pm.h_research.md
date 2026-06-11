# Research: sources/bpf-next/arch/arm/mach-dove/pm.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-dove/pm.h`
- Purpose and role: Dove PMU/clock-gating register definitions.
- Key symbols/config: `CLOCK_GATING_CONTROL` bit indices/masks, `PMU_INTERRUPT_CAUSE`, reset/power/isolation masks for video/GPU domains.
- Dependencies, risks, study notes: used by clock and PMU-domain code in `common.c`; values are low-level hardware ABI.
