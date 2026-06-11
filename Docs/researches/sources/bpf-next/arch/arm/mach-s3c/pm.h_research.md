# Research: sources/bpf-next/arch/arm/mach-s3c/pm.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/pm.h`
- Purpose: public PM declarations for this subtree, with `CONFIG_SAMSUNG_PM`/`CONFIG_PM_SLEEP`/`CONFIG_GPIO_SAMSUNG` stubs.
- Dependencies/integration: included by board, core, and helper files; centralizes wake-mask globals, CPU suspend hooks, and GPIO/core PM entry points. Study note: comment says `s3c_irq_wake` is from `sleep.S`, but only its declaration is visible here.
