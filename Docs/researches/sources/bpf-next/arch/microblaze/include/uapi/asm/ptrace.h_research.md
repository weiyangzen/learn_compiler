# Research: sources/bpf-next/arch/microblaze/include/uapi/asm/ptrace.h

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/include/uapi/asm/ptrace.h`
Defines the userspace-visible `struct pt_regs` layout and `PT_*` byte offsets used by ptrace/GDB stubs. This is one of the most ABI-sensitive headers because assembly entry code, `asm-offsets.c`, KGDB, and ptrace all depend on exact ordering; any field movement must regenerate offsets and keep tool expectations aligned.
