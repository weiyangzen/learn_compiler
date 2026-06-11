# Research: sources/bpf-next/arch/arm/include/asm/stackprotector.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/stackprotector.h`
Purpose: ARM stack-canary boot initialization. Key symbols/config: global `__stack_chk_guard`, `boot_init_stack_canary()`, `CONFIG_STACKPROTECTOR_PER_TASK`. Dependencies/integration: writes per-task canary and optionally legacy global guard during early boot/non-returning init paths. Risks/study notes: comment explains why ARM normally uses a global guard unless a GCC plugin/per-task mode rewrites accesses.
