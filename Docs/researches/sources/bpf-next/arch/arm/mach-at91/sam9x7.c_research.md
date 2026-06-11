# Research: sources/bpf-next/arch/arm/mach-at91/sam9x7.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-at91/sam9x7.c`
- Purpose and role: DT machine descriptor for SAM9X7.
- Key symbols/config: `sam9x7_dt_board_compat`, `.init_late = sam9x7_pm_init`.
- Dependencies, risks, study notes: thin glue; PM feature set is constrained by what `sam9x7_pm_init()` enables in `pm.c`.
