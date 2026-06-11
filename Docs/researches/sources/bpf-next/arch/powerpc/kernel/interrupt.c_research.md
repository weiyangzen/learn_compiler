# Research: sources/bpf-next/arch/powerpc/kernel/interrupt.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/interrupt.c`
Purpose: C-side interrupt/syscall exit preparation for PowerPC, covering user and kernel return paths, restart handling, KUAP restore, TM/FPU restore, and soft-mask retry logic.

Important symbols/configuration: `prep_irq_for_enabled_exit()` coordinates tracing and hard-disable policy via `interrupt_exit_not_reentrant`; `interrupt_exit_user_prepare_main()` drains `_TIF_*` work, restores math/TM state, validates SRR state, restores KUAP, and updates accounting; `syscall_exit_prepare()` converts syscall return/error conventions and handles `_TIF_PERSYSCALL_MASK` / tracing; `interrupt_exit_kernel_prepare()` handles preemption, soft-pending replay, and `_TIF_EMULATE_STACK_STORE`. `CONFIG_PPC64`, `CONFIG_PPC_BOOK3S_64`, `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_PPC_FPU`, `CONFIG_PREEMPT_DYNAMIC`, and KUAP-related config materially change behavior.

Dependencies/integration: tightly coupled to low-level assembly return stubs in `interrupt_64.S`, PACA state (`irq_happened`, SRR-valid flags, `tm_scratch`), thread flags, context tracking, tracing, scheduler entry points, and math/TM restore helpers.

Risks: correctness depends on subtle ordering of `trace_hardirqs_*`, MSR EE/RI manipulation, PACA pending bits, and SRR validity races with NMIs; retry paths (`goto again`) intentionally re-run exit preparation when lazy interrupts appear; stack-store emulation is explicitly non-restartable.

Study notes: track the user path first (`syscall_exit_prepare()` -> `interrupt_exit_user_prepare_main()`), then kernel return/restart variants; `check_return_regs_valid()` is a debug integrity check plus fixup for clobbered SRRs, not normal control flow.
