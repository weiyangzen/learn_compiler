# Research: sources/bpf-next/arch/arm/mach-at91/pm.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-at91/pm.h`
- Purpose and role: shared PM ABI between C and assembly for AT91 suspend logic.
- Key symbols/config: PM mode constants (`AT91_PM_STANDBY`..`AT91_PM_BACKUP`), memory-controller IDs, and `struct at91_pm_data` containing PMC/RAMC/PHY/SHDWC/SFRBU pointers plus PMC metadata and selected mode.
- Dependencies, risks, study notes: included by both `pm.c` and `pm_suspend.S`; field order matters because `pm_data-offsets.c` exports offsets consumed by assembly. Any struct layout change must be reflected through regenerated offsets and reviewed against SRAM stub expectations.
