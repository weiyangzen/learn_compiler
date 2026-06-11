# Research: sources/binutils-gdb/gdb/nat/mips-linux-watch.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/mips-linux-watch.h`
- Purpose: declarations and fallback kernel-ABI structs/macros for MIPS hardware watch registers.
- Important symbols/configuration: optional definitions of `PTRACE_GET_WATCH_REGS`/`PTRACE_SET_WATCH_REGS`, `enum pt_watch_style`, `mips32_watch_regs`, `mips64_watch_regs`, `pt_watch_regs`, IRW bit macros, `struct mips_watchpoint`, and exported helper prototypes.
- Dependencies/integration: includes `<asm/ptrace.h>` and `break-common.h`; the `.c` file treats these structs as the ptrace ABI.
- Risks/study notes: structure alignment is forced to 8 bytes to match kernel expectations across compiler versions. Like the AArch64 sigcontext header, this file is ABI glue and highly sensitive to layout drift.
