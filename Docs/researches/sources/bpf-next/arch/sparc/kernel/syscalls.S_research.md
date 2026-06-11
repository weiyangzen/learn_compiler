# Research: sources/bpf-next/arch/sparc/kernel/syscalls.S

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/syscalls.S`
- Purpose: assembly syscall/trap glue for execve variants, sigreturn, fork/clone, exit, syscall dispatch, and return-path error/carry handling.
- Important symbols: `sys64_execve`, `sys32_execve`, `sys_rt_sigreturn`, `sys_vfork`, `sys_fork`, `sys_clone`, `ret_from_fork`, `sparc_exit[_group]`, `linux_sparc_syscall[32]`, `ret_sys_call`.
- Dependencies: generated syscall tables (`sys_call_table32/64`), thread-info flags (`TI_FLAGS`, `TI_SYS_NOERROR`, `TI_NEW_CHILD`), tracing hooks, and SPARC register-window semantics (`flushw`).
- Integration role: this is the architectural syscall fast path and return convention encoder, including SPARC’s carry-bit error reporting in `TSTATE`.
- Risks/study: dispatch/tracing split between native and compat paths is performance-sensitive; restart/error handling updates `%tpc/%tnpc` and carry bits manually, so this file is key when debugging syscall ABI regressions.
