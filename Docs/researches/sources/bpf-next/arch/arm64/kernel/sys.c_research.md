# Research: sources/bpf-next/arch/arm64/kernel/sys.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/sys.c`
Purpose: native AArch64 syscall definitions and syscall table construction. Visible logic is small: `mmap` validates page-aligned byte offsets before `ksys_mmap_pgoff()`, `arm64_personality` rejects `PER_LINUX32` when 32-bit EL0 is unsupported, and the rest is macro machinery that builds `__arm64_*` pt_regs wrappers and `sys_call_table[]` from `asm/syscall_table_64.h`. Dependencies are generic syscall helpers and the generated syscall table header. Study note: most behavior lives in included tables, so this file’s main role is ABI wrapping and defaulting unknown entries to `__arm64_sys_ni_syscall`.
