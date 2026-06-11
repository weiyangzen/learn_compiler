# Research: sources/bpf-next/arch/arm/mach-at91/pm_data-offsets.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-at91/pm_data-offsets.c`
- Purpose and role: kbuild helper emitting numeric offsets for `struct at91_pm_data`.
- Key symbols/config: `DEFINE(PM_DATA_...)` entries for PMC, RAMC, RAMC PHY, mode, SHDWC, SFRBU, PMC MCKR offset/version/MCK count.
- Dependencies, risks, study notes: forms the C-to-assembly contract for `pm_suspend.S`. Missing or stale offsets would silently corrupt suspend behavior, so this file is effectively ABI tooling.
