# Research: sources/bpf-next/arch/mips/include/asm/pm-cps.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/pm-cps.h`
- Purpose: CPS power-management state declarations for systems where coherence/power control is core-scoped.
- Key symbols: `coupled_coherence` macro, `enum cps_pm_state`, `cps_pm_support_state()`, and `cps_pm_enter_state()`.
- Dependencies/integration/risk: depends on CPU generation / MIPS MT config; consumed by suspend/idle code coordinating per-core state transitions. Risk is synchronization: comments note that coupled VPEs must enter assisted states in unison.
