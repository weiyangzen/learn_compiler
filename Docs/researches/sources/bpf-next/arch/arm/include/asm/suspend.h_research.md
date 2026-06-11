# Research: sources/bpf-next/arch/arm/include/asm/suspend.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/suspend.h`
Purpose: suspend/resume entry points and save-area helper definitions. Key symbols/config: `struct sleep_save_sp`, `cpu_resume*()`, `cpu_suspend()`, `__cpu_suspend_save()`. Dependencies/integration: used by ARM suspend code and low-level resume assembly. Risks/study notes: save-pointer handling is physical-address aware, so coordination with assembly is likely tight.
