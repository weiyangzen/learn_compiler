# Research: sources/bpf-next/arch/powerpc/include/asm/syscall_wrapper.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/syscall_wrapper.h`
- PowerPC-specific macro backend for `CONFIG_ARCH_HAS_SYSCALL_WRAPPER`.
- It maps arguments from `pt_regs->gpr[3..8]`, defines `__SYSCALL_DEFINEx` to generate wrapper, sign-extension, testing, and protected call layers, and provides `SYSCALL_DEFINE0` plus `COND_SYSCALL`.
- Integration role is compile-time generation of syscall entry wrappers matching PowerPC register ABI.
- Study note: the entire wrapper scheme assumes the first six syscall arguments live in GPR3-8, which is the core ABI fact this header codifies.
