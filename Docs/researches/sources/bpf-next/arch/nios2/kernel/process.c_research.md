# Research: sources/bpf-next/arch/nios2/kernel/process.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/process.c`
Purpose: arch process-management glue. Important functions are machine power/restart/halt stubs, `show_regs()`, `copy_thread()`, `dump()`, `__get_wchan()`, `start_thread()`, and `nios2_clone()`; it depends on `task_pt_regs`, `switch_stack`, and syscall ABI. Integration role: task creation, crash diagnostics, reboot, and exec setup; risks: restart/poweroff are board-minimal busy loops or direct jumps, and `copy_thread()` relies on exact stack framing.
