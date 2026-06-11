# Research: sources/bpf-next/arch/sparc/kernel/ptrace_64.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/ptrace_64.c`
- Purpose: SPARC64 ptrace support, including compat 32-bit regsets and syscall trace hooks.
- Important symbols: `flush_ptrace_access()`, `regwindow64_get()/set()`, 64-bit and compat `genregs*`/`fpregs*` handlers, `compat_arch_ptrace()`, `arch_ptrace()`, `syscall_trace_enter()`, `syscall_trace_leave()`, `regs_query_register_offset()`, `regs_get_kernel_stack_nth()`.
- Key behavior: handles D-cache/I-cache coherence after ptrace memory access on non-hypervisor systems, exports both native and compat register views, and wires ptrace tracing into seccomp, audit, and tracepoint entry/exit paths.
- Dependencies/integration: depends on TLB type, FPU/window save helpers, `trace/events/syscalls`, audit/seccomp, `task_user_regset_view()`, and kernel stack pointer helpers.
- Risks/study notes: compat paths manually read/write 32-bit register windows and are easy to break; cache flush logic is microarchitecture-sensitive (`spitfire`, aliasing); only selected `tstate` bits are writable through regsets.
