# Research: sources/bpf-next/arch/loongarch/kernel/syscall.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/syscall.c`
- Defines LoongArch syscall entry handling and the architecture syscall table.
- `SYSCALL_DEFINE6(mmap)` and `mmap2` validate offset alignment and translate to `ksys_mmap_pgoff()` with different shift conventions.
- `sys_call_table[]` is populated from `asm/syscall_table_32.h` or `_64.h`; `do_syscall()` reads syscall number from `regs->regs[11]`, records restart state in `regs->regs[0]`, advances `csr_era`, saves original `a0`, and dispatches through a nospec-bounded table lookup.
- Entry/exit integration uses `syscall_enter_from_user_mode()`, `add_random_kstack_offset()`, and `syscall_exit_to_user_mode()`.
- Study note: LoongArch uses `regs->regs[4]` as both argument/return register and as temporary error default `-ENOSYS`; signal restart code in `signal.c` relies on the restart flag convention here.
