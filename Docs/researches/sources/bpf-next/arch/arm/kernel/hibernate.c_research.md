# Research: sources/bpf-next/arch/arm/kernel/hibernate.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/hibernate.c`
Purpose: ARM hibernation save/restore plumbing. Important symbols/config: `pfn_is_nosave()`, processor state save/restore around FIQ, `arch_save_image()`, `swsusp_arch_suspend()`, `arch_restore_image()`, `resume_stack`, and `swsusp_arch_resume()`. Dependencies/integration: uses `cpu_suspend`, idmap switching, `restore_pblist`, and soft restart into `cpu_resume`. Risks/study: resume runs on a temporary `__nosavedata` stack because normal stack memory gets restored underneath execution.
