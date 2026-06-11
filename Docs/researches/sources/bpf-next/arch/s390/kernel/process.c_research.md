# Research: sources/bpf-next/arch/s390/kernel/process.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/process.c`
Purpose: contains s390 process/thread lifecycle pieces: fork/thread setup, exec-time state resets, context switching, and stack/randomization helpers.

- `__ret_from_fork()` finishes scheduling and either invokes the kernel-thread entry function from saved GPRs or transitions back to user mode after clearing `PIF_SYSCALL`.
- `arch_setup_new_exec()` updates lowcore PID/LPP state for the new task; `arch_release_task_struct()` releases runtime-instrumentation and guarded-storage allocations.
- `arch_dup_task_struct()` saves user FPU state, clones the task struct, and explicitly clears kernel FPU flags plus RI/GS control-block pointers to avoid double ownership on fork failure.
- `copy_thread()` builds the initial kernel stack frame and child `pt_regs` image. Kernel threads get a synthetic kernel PSW and entry args in GPRs 9/10; user threads clone current regs, clear RI in copied PSW, optionally install TLS in ACRs 0/1, and initialize restart metadata.
- `__switch_to()` is the arch context-switch core: save user/kernel FPU, ACRs, RI CB, GS CB; call `update_cr_regs(next)`; restore the next task’s state; then jump to assembly switch.
- `__get_wchan()` walks frames until it leaves scheduler functions, returning a blocked task’s wait channel.
- Risks: this code is tightly coupled to s390 register/stack conventions and lowcore semantics; incorrect ordering around save/restore of RI/GS/FPU state would corrupt task context.
