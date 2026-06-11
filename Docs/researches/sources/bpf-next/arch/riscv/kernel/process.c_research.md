# Research: sources/bpf-next/arch/riscv/kernel/process.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/process.c`
Mixed process/thread lifecycle code for RISC-V: idle entry, register dumping, ELF compat detection, thread start setup, fork/clone state copying, vector/FPU/shadow-stack cleanup, and tagged-address ABI control. It is a central architecture process-management file.

Important runtime entry points include `arch_cpu_idle()`, `start_thread()`, `flush_thread()`, `arch_dup_task_struct()`, `copy_thread()`, and `arch_release_task_struct()`. `start_thread()` initializes privilege/status bits, optionally restores initial FP state, resets user CFI state, and selects `SR_UXL_32`/`SR_UXL_64` on 64-bit builds. `copy_thread()` splits kernel-thread and user-thread setup, integrates shadow-stack allocation via `shstk_alloc_thread_stack()`, disables vector status in copied regs, allocates vector context if needed, and sets the return trampoline to `ret_from_fork_*_asm`.

The `CONFIG_RISCV_ISA_SUPM` block implements tagged address ABI control via `set_tagged_addr_ctrl()` / `get_tagged_addr_ctrl()`, sysctl `abi/tagged_addr_disabled`, supported PMLEN probing in `tagged_addr_init()`, and an mm-level lock bit `MM_CONTEXT_LOCK_PMLEN`. Risks center on feature gating and multi-threaded mm consistency: enabling pointer masking is rejected for compat threads and for shared mm contexts already locked to another PMLEN.

Study note: `__show_regs()` prints symbolized `epc`/`ra` first for kernel mode, then raw register values, including shadow-stack pointer via `get_active_shstk(current)`.
