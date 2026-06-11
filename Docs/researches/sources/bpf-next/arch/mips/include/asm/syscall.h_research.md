# Research: sources/bpf-next/arch/mips/include/asm/syscall.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/syscall.h`
- MIPS syscall register ABI helper layer implementing the asm-generic syscall access hooks for tracing, seccomp, ptrace, audit, and restart paths.
- Important pieces: indirect O32 `syscall()` detection via `regs->regs[2] == __NR_syscall`, per-task cached syscall number in `thread_info->syscall`, argument extraction from `regs[4..]` vs `regs->args[]`, and arch audit tagging in `syscall_get_arch()`.
- Risks/study notes: O32/N32/N64 and 32-bit-register compat handling are intertwined; changing register selection or sign-extension rules would break tracing, seccomp filtering, or userspace ABI.
