# Research: sources/bpf-next/arch/parisc/include/asm/ptrace.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/ptrace.h`
Ptrace/register helpers: user-mode tests, IP/SP extraction, register queries, and register-value accessors over `struct pt_regs`. It integrates with ptrace, core dump, signals, and seccomp; the privilege bits encoded in `iaoq` are the main subtlety.
