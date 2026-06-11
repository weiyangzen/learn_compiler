# Research: sources/binutils-gdb/gdb/nat/linux-ptrace.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/linux-ptrace.h`
- Purpose: Linux ptrace constant normalization and declarations for the support routines implemented in `linux-ptrace.c`.
- Important symbols/configuration: fallback definitions for `PTRACE_GETSIGINFO`, `PTRACE_GETREGSET`, `PTRACE_EVENT_*`, `PTRACE_O_*`, `PTRACE_O_EXITKILL`, FDPIC constants, `__WALL`, and architecture-specific `GDB_ARCH_IS_TRAP_BRKPT/HWBKPT` macros.
- Dependencies/integration: includes `nat/gdb_ptrace.h`; abstracts over kernel/header differences so generic Linux-native code can reason about stop causes and ptrace options uniformly.
- Risks/study notes: trap classification is architecture-specific because Linux kernels report `si_code` differently, especially on x86, PowerPC, and MIPS. Those macros are central to correct breakpoint/watchpoint discrimination.
