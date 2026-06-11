# Research: sources/bpf-next/arch/arm/mach-s3c/pm-common.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/pm-common.h`
- Purpose: declares `struct sleep_save`, `SAVE_ITEM(x)`, and common PM helper prototypes.
- Dependencies/integration: shared contract between PM implementation files and SoC-specific save lists. Study note: `reg` is typed as `void __iomem *`, so save lists are register-address tables, not offsets.
