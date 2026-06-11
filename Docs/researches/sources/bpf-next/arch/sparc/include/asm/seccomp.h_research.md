# Research: sources/bpf-next/arch/sparc/include/asm/seccomp.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/seccomp.h`
Purpose: SPARC seccomp arch shim. It defines `__NR_seccomp_sigreturn_32` as `__NR_sigreturn` and then relies on `asm-generic/seccomp.h`. Integration is with compat syscall restart/return paths; risk is minimal but ABI-sensitive for 32-bit signal trampolines.
