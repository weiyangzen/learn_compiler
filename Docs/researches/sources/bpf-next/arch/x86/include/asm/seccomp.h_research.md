# Research: sources/bpf-next/arch/x86/include/asm/seccomp.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/seccomp.h`
- x86 seccomp arch-number mapping. Defines native/compat audit arch IDs, syscall-count constants, and a few syscall-number aliases such as `__NR_seccomp_sigreturn`.
- Integration is seccomp filter dispatch/caching across x86-64, ia32, and compat. Risk: x32 is explicitly treated as out-of-range for syscall-cache purposes, so filters must handle it in BPF rather than cached lookup assumptions.
