# Research: sources/bpf-next/arch/powerpc/include/asm/linkage.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/linkage.h`
ABI-v1-only syscall/linkage asm helpers. Under `CONFIG_PPC64_ELF_ABI_V1` it defines `cond_syscall()` and `SYSCALL_ALIAS()` macros that emit `.weak`, `.globl`, and dotted-function symbol aliases. Integration role is symbol-level compatibility for syscall stubs and aliases on the old PPC64 ELF ABI. Risk/study note: dotted symbol handling is PPC64 ABI-specific and easy to overlook when touching assembly/linkage.
