# Research: sources/bpf-next/arch/s390/include/uapi/asm/ucontext.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/ucontext.h`
Defines `struct ucontext` and `struct ucontext_extended`, including flags for high GPRs and vector regs. This is the signal-frame userspace ABI paired with `sigcontext.h`, with extension growth explicitly anticipated.
