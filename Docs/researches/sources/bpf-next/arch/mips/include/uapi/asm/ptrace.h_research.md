# Research: sources/bpf-next/arch/mips/include/uapi/asm/ptrace.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/ptrace.h`
- Userspace ptrace ABI for MIPS register sets, request numbers, and hardware watchpoint register formats.
- Important symbols: `struct pt_regs`/`user_pt_regs`, `FPR_BASE` etc., `PTRACE_GET/SETREGS`, compat 32-on-64 peek/poke requests, `struct pt_watch_regs`, and watch-style enums.
- Risks/study notes: register struct and watch-register layouts are debugger ABI; comments note sign extension and shared 32/64-bit format expectations.
