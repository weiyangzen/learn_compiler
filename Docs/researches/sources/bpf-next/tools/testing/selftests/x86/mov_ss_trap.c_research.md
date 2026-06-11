# Research: sources/bpf-next/tools/testing/selftests/x86/mov_ss_trap.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/mov_ss_trap.c`
- Purpose: stress-tests the odd architectural interaction between watchpoints on `MOV SS` and deferred `#DB` delivery across many subsequent kernel-entry instructions.
- Important symbols/config: child process uses ptrace to install DR0/DR1/DR7 watchpoints; handlers `sigtrap`, `handle_and_return`, `handle_and_longjmp`; inline assembly sequences for `INT3`, `INT $3`, `ICEBP`, `CLI`, faults, `SYSCALL`, `SYSENTER`, `INT $0x80`.
- Dependencies: ptrace debug-register access, signal/ucontext support, x86 instruction semantics, optional `PR_SET_PTRACER_ANY`.
- Integration role: regression coverage for bugs around deferred debug exceptions during sensitive entry paths, including historical CVEs cited in comments.
- Risks: architecture/emulator differences are expected (`ICEBP`, `SYSENTER`, `SYSCALL`); test mainly checks “kernel survives and signals sensibly,” not fine-grained state restoration everywhere.
- Study notes: the watchpoint on `breakpoint_insn` intentionally tests interaction between a pending watchpoint trap and an actual breakpoint trap.
