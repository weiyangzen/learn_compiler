# Research: sources/bpf-next/arch/arm64/include/asm/entry-common.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/entry-common.h`
Purpose: arm64 entry/exit helpers shared by exception paths. Key symbols: `ARCH_EXIT_TO_USER_MODE_WORK`, `arch_exit_to_user_mode_work()`, `arch_irqentry_exit_need_resched()`. Depends on MTE/FPSIMD thread flags, signal delivery, and system capability finalization; integrates with common kernel entry code. Risks/study: IRQ-exit rescheduling is blocked both for NMI-like paths and before cpufeature enablement finalizes.
