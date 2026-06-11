# Research: sources/bpf-next/arch/parisc/kernel/entry.S

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/kernel/entry.S`
Purpose: core PA-RISC low-level entry/exit assembly for traps, interrupts, syscalls, context switch, TLB miss handlers, ftrace hooks, and stack switching.

Important symbols/configuration:
- Defines fault vectors (`fault_vector_20`, optional `fault_vector_11`) with per-trap handlers.
- `_switch_to` saves callee registers/FPRs, swaps kernel stack and saved KPC/KSP, then restores next task.
- `intr_save`, `intr_extint`, `intr_return`, `syscall_exit`, `syscall_exit_rfi` implement full exception/syscall lifecycle.
- TLB miss macros:
  - `get_pgd`, `space_check`, `L2_ptep`, `L3_ptep`, `ptl_lock`, `ptl_unlock`, `make_insert_tlb`, alias-region handling.
  - Separate 32-bit/64-bit and PA1.1/PA2.0 paths for ITLB/DTLB/non-access/dirty-bit faults.
- Uses `__ARCH_SPIN_LOCK_UNLOCKED_VAL` in page-table lock release path.
- Gateway/syscall wrappers for `clone`, `clone3`, `fork`, `vfork`, `sys_rt_sigreturn`.
- Ftrace/mcount/dynamic-ftrace/function-graph-tracer entry stubs are present under config gates.
- `call_on_stack` switches to a provided stack and invokes a function.
- `get_register` / `set_register` helper tables support non-access TLB emulation paths.

Dependencies/integration:
- Consumes generated offsets from `asm-offsets.h`, thread flags, trap codes, cache constants, syscall numbers, TLB/page-table format constants, and many C entry points (`handle_interruption`, `schedule`, `do_notify_resume`, `preempt_schedule_irq`, `ftrace_*`).

Risks/study notes:
- This is the tightest C/assembly ABI boundary in the subset.
- Many code paths differ by `CONFIG_64BIT`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_TLB_PTLOCK`, tracing, preemption, and SMP.
- Comments document subtle semantics:
  - shadowed vs non-shadowed registers across `rfir`
  - need for exact post-TLB-insert pipeline spacing
  - gateway-page exception to normal space checks
  - syscall vs interrupt return distinctions for signals and ptrace
- Small changes to register save order, bit positions, or generated offsets will cause silent corruption rather than clean build failures.
