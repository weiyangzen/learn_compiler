# Research: sources/bpf-next/arch/sparc/kernel/systbls.h

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/systbls.h`
- Purpose: internal declarations for SPARC syscall entrypoints and compat adapters used across C and assembly glue.
- Important symbols: prototypes for `sys_getpagesize`, `sys_sparc_pipe`, `sys_nis_syscall`, `sparc_breakpoint`, compat `stat64`/pread/pwrite/fallocate wrappers, and sparc64-only syscalls such as `sys_utrap_install` and `sys_memory_ordering`.
- Dependencies: `CONFIG_SPARC32/64`, compat types, and `asm/utrap.h`.
- Integration/risk/study: header binds together generated syscall-table entries, C implementations, and assembly call sites; naming mismatches here would surface as link failures or wrong entry bindings.
