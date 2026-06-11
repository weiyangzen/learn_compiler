# Research: sources/bpf-next/arch/m68k/kernel/ptrace.c

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/ptrace.c`
- Implements ptrace register access, single-step control, syscall trace hooks, and minimal regset support for FDPIC ELF core dumps.
- Important symbols: `regoff[]`, `get_reg()/put_reg()`, `user_enable_single_step()`, `arch_ptrace()`, `syscall_trace_enter()/leave()`, `task_user_regset_view()`.
- Integration/risk/study notes: stack/register mapping is architecture-specific and sensitive to `stkadj` and split `switch_stack`/`pt_regs` layout; SR writes are masked by `SR_MASK`. Good study entry: how `PT_USP`, `PT_SR`, and `PT_PC` are treated specially.
