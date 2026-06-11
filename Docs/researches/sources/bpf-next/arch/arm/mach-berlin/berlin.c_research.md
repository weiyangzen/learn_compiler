# Research: sources/bpf-next/arch/arm/mach-berlin/berlin.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-berlin/berlin.c`
- Purpose and role: DT machine descriptor for Marvell Berlin.
- Key symbols/config: `berlin_dt_compat`, hardcoded PL310/Tauros L2 aux value/mask.
- Dependencies, risks, study notes: comment notes historical dependence on DT L2CC probing; no runtime init here.
