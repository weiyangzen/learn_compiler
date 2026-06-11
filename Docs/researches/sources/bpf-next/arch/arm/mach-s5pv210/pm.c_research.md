# Research: sources/bpf-next/arch/arm/mach-s5pv210/pm.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s5pv210/pm.c`
- Purpose: S5PV210 suspend implementation with local save/restore helpers, wake-mask handling, WFI sleep entry, syscore late-restore for preserved registers, and suspend-ops registration.
- Dependencies/integration: uses `regs-clock.h` for all power registers and common Samsung PM helper/debug APIs from `linux/soc/samsung/s3c-pm.h`. Risks: only one core register (`S5P_MDNIE_SEL`) is explicitly saved here, VIC wake support is marked TODO, and no-wakeup detection relies on both internal and EINT masks being all ones.
