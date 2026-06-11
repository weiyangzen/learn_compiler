# Research: sources/bpf-next/arch/csky/include/uapi/asm/ptrace.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/uapi/asm/ptrace.h`
Defines the userspace-visible `struct pt_regs` and `struct user_fp` layouts. The file documents ABIv1/v2 register mappings and conditionally includes `exregs`, `rhi`, `rlo`, and `dcsr`. It is foundational for ptrace, core dumps, signal frames, and perf; risk is any layout drift because multiple kernel paths index these structs by raw offsets.
