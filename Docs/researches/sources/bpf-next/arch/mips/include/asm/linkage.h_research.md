# Research: sources/bpf-next/arch/mips/include/asm/linkage.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/linkage.h`
MIPS linkage/alias helper header. It provides `cond_syscall(x)` for weak-linking missing syscalls to `sys_ni_syscall` and `SYSCALL_ALIAS(alias, name)` for assembler-level symbol aliases. Dependency footprint is minimal (`asm/asm.h` for assembler builds); integration role is build/link-time symbol plumbing rather than runtime logic. Study note: these macros matter when tracing syscall ABI exposure and fallback behavior.
