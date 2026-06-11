# Research: sources/bpf-next/arch/csky/include/uapi/asm/sigcontext.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/uapi/asm/sigcontext.h`
Defines `struct sigcontext` as a snapshot of `pt_regs` plus floating-point state. It is embedded in signal frames and restored by `signal.c`. ABI stability is the key concern here.
