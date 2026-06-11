# Research: sources/bpf-next/arch/powerpc/kernel/process.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/process.c`
- Purpose: core PowerPC process/thread machine-state management: FP/Altivec/VSX/SPE save/restore, transactional memory handling, context switching, thread creation, debug/watchpoints, register dumps, and misc prctl-style controls.
- Important symbols/config: facility control helpers (`msr_check_and_set()`, `giveup_*()`, `flush_*_to_thread()`, `restore_math()`), TM paths (`tm_reclaim_*()`, `tm_recheckpoint_*()`, `restore_tm_state()`), context switch `__switch_to()`, fork/exec paths `copy_thread()`, `start_thread()`, diagnostics `show_regs()` / `show_stack()`. Heavy config branching: `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_PPC_FPU`, `CONFIG_ALTIVEC`, `CONFIG_VSX`, `CONFIG_SPE`, `CONFIG_PPC64`, debug-register configs.
- Dependencies: low-level MSR/SPR access, scheduler/thread structs, PACA/MMU helpers, trap/stack macros, hardware breakpoint backends, livepatch/kprobes/ftrace interactions.
- Integration role: this is the architecture’s central task-state engine, coordinating lazy/non-lazy math state, TM checkpointed state, debug registers, kernel/user thread startup, and backtrace/register reporting.
- Risks: extremely configuration-sensitive; many correctness conditions rely on preemption/IRQ state, TM mode, and exact MSR bit transitions; context-switch ordering is critical because some code after `_switch()` never runs for freshly created tasks.
- Study notes: break it into domains when reading: facility state management, TM, debug/watchpoints, switch/fork/exec, and diagnostics. The lazy restore model and TM interactions are the highest-complexity areas.
