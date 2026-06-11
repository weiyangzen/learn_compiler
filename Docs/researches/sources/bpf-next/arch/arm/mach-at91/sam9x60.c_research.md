# Research: sources/bpf-next/arch/arm/mach-at91/sam9x60.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-at91/sam9x60.c`
- Purpose and role: DT machine descriptor for SAM9X60.
- Key symbols/config: `sam9x60_dt_board_compat`, `DT_MACHINE_START(...).init_late = sam9x60_pm_init`.
- Dependencies, risks, study notes: only wires platform match to late PM initialization; real behavior lives in `pm.c`.
