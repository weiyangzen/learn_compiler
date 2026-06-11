# Research: sources/bpf-next/arch/s390/kernel/syscall.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/syscall.c`
- Defines the s390 syscall dispatch table and a few non-generic syscall entry points with s390-specific ABI quirks.
- `sys_call_table` is generated from `asm/syscall_table.h`; wrappers include `s390_ipc` (5-argument demux variant), `s390_personality`, and `ni_syscall`.
- `__do_syscall()` is the real user->kernel syscall entry path: copies old PSW/int-code from lowcore, updates timers, enables IRQs, decodes syscall number from SVC immediate or `%gpr1`, handles restart_syscall PC rewind, runs ptrace/seccomp/etc via `syscall_enter_from_user_mode_work()`, then dispatches through `sys_call_table`.
- The ptrace ABI conflict around `gpr2` is handled with `PIF_SYSCALL_RET_SET`; if set, the syscall is skipped after entry work.
- Dependencies: lowcore fields, generic entry-common helpers, `array_index_nospec`, and generated syscall headers.
- Risks/study notes: syscall-number sourcing from either instruction immediate or register is s390-specific; restart handling uses `restart_block.arch_data` semantics that are easy to misread.
