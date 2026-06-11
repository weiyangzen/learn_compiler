# Research: sources/bpf-next/arch/arm/mach-at91/sama7.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-at91/sama7.c`
- Purpose and role: DT machine descriptor for SAMA7.
- Key symbols/config: `sama7_dt_board_compat`, `.init_late = sama7_pm_init`.
- Dependencies, risks, study notes: suspend/backup implementation is entirely delegated to `pm.c`/`pm_suspend.S`.
