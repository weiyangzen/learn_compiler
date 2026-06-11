# Research: sources/bpf-next/arch/openrisc/kernel/ptrace.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/ptrace.c`
- Purpose: regset implementation, register offset lookup helpers, syscall trace hooks, and ptrace detach handling.
- Important symbols: `genregs_get/set`, optional `fpregs_get/set`, `user_or1k_native_view`, `regs_query_register_offset`, `regs_get_kernel_stack_nth`, `do_syscall_trace_enter/leave`.
- Dependencies/integration: tied to UAPI `user_regs_struct`, `pt_regs`, audit, generic regset/core-dump code, and thread flags.
- Risks/study notes: userspace may not modify `sr`; general regset exports `r0` as zero regardless of internal frame. Stack-nth helper only checks same stack-page window, not semantic validity.
