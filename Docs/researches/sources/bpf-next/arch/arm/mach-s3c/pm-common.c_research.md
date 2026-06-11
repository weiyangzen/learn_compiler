# Research: sources/bpf-next/arch/arm/mach-s3c/pm-common.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/pm-common.c`
- Purpose: generic PM save/restore loops over `struct sleep_save` arrays, with normal and “core” restore variants.
- Dependencies/integration: used by SoC PM code to preserve registers across suspend. Risk: `s3c_pm_do_restore()` logs live register contents before writing, while `_core` intentionally avoids side effects and should remain minimal.
