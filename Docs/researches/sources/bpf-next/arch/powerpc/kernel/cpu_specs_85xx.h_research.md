# Research: sources/bpf-next/arch/powerpc/kernel/cpu_specs_85xx.h

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_specs_85xx.h`
- Purpose: PVR match table for 32-bit e500/e500v2 85xx parts.
- Important symbols: `COMMON_USER_BOOKE`, `cpu_specs[]` entries for `e500`, `e500v2`, and a generic fallback.
- Dependencies: `__setup_cpu_e500v1/v2`, `machine_check_e500`, feature bundles `CPU_FTRS_E500*`, and `cpu_down_flush_e500v2`.
- Integration role: selects SPE/EFP-visible user capabilities, MMU type, PMC count, and optional hotplug flush logic for early Freescale embedded parts.
- Risks/study notes: fallback entry is broad and less feature-rich; user-visible capability bits differ materially between e500 and e500v2.
