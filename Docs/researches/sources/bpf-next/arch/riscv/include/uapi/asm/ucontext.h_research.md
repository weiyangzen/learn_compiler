# Research: sources/bpf-next/arch/riscv/include/uapi/asm/ucontext.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/uapi/asm/ucontext.h`
Userspace `ucontext` layout. It contains flags, link, stack, sigmask plus reserved expansion padding, ending in `sigcontext` for future extensibility. Integration role is signal/`getcontext`-style ABI; study point is the explicit design choice to reserve space before `uc_mcontext`.
