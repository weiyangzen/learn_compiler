# Research: sources/bpf-next/arch/openrisc/include/asm/processor.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/processor.h`
Purpose: CPU/task architecture definitions for OpenRISC. Important items are `KERNEL_SR`/`USER_SR`, `TASK_SIZE`, `TASK_UNMAPPED_BASE`, minimal `thread_struct` with `fpcsr`, `task_pt_regs()`, `INIT_SP`, `KSTK_EIP/ESP`, and prototypes `start_thread()`, `__get_wchan()`, `show_registers()`. Integration role: scheduler, exec, and debug glue.
