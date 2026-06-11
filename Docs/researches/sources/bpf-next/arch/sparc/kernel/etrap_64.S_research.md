# Research: sources/bpf-next/arch/sparc/kernel/etrap_64.S

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/etrap_64.S`
Purpose: SPARC64 trap/syscall/IRQ entry preparation, including trap-level capture and window spill logic. Important symbols: `etrap`, `etrap_irq`, `etrap_syscall`, `etraptl1`, `TRAP_LOAD_THREAD_REG`, `ETRAP_PSTATE*`, `TI_SYS_NOERROR`, `TI_FPDEPTH`, Sun4v/Sun M7 patch sections. Dependencies: v9 privileged registers, thread/trap stack layout, patchable fast-window-control and MMU instructions, later trap handlers. Integration role: canonicalizes privileged state, saves trap registers into `pt_regs`, handles user/kernel spill cases, and prepares the CPU to enter common kernel trap code. Risks/study notes: ADI-related `TSTATE_MCDE`/`%pmcdper` patch hooks matter for memory-tag correctness; TL>1 capture format is implicit ABI with later diagnostics code.
