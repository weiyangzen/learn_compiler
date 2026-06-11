# Research: sources/bpf-next/arch/hexagon/include/asm/thread_info.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/thread_info.h`
Purpose: low-level per-thread state at the base of the kernel stack. Key items: `THREAD_SHIFT=12`, `thread_info` stores `task`, `flags`, `cpu`, `preempt_count`, `regs`, `sp`; `INIT_THREAD_INFO` initializes bootstrap state; `current_thread_info()` uses a dedicated register; TIF bit definitions drive return-to-user work. Dependencies/integration: consumed by trap entry, scheduler, signal, and SMP code; assembly offsets are generated from this layout. Risks/study: current-thread access is ABI-sensitive because the register name comes from `THREADINFO_REG`; flags layout is part of assembly fast paths.
