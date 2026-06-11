# Research: sources/bpf-next/arch/sh/include/uapi/asm/ptrace_32.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/uapi/asm/ptrace_32.h`
Defines register-number conventions, `struct pt_regs`, and `struct pt_dspregs` layout for 32-bit SH. This is critical debugger/signal ABI, and offsets/order must match low-level entry code and ptrace implementation exactly.
