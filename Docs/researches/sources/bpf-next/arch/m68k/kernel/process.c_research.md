# Research: sources/bpf-next/arch/m68k/kernel/process.c

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/process.c`
- Process/thread architecture support: idle/reboot/halt/poweroff hooks, register dump, clone wrappers, thread copy/setup, FPU save/restore for fork/core dump, and stack-frame based `__get_wchan()`.
- Important symbols: `m68k_clone()`, `m68k_clone3()`, `copy_thread()`, `elf_core_copy_task_fpregs()`, `ret_from_fork`, `ret_from_kernel_thread`, `show_regs()`.
- Integration/risk/study notes: deeply tied to `pt_regs`, `switch_stack`, FPU format differences, and thread layout. Clone wrappers unpack syscall arguments from registers instead of generic calling convention; `copy_thread()` is the key study point.
