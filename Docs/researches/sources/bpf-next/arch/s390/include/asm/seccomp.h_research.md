# Research: sources/bpf-next/arch/s390/include/asm/seccomp.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/seccomp.h`
Architecture seccomp glue mapping the mandatory seccomp-visible syscall numbers to s390 syscall numbers and declaring native arch metadata (`AUDIT_ARCH_S390X`, `NR_syscalls`, `"s390x"`). It mostly delegates to `asm-generic/seccomp.h`; study it alongside syscall numbering because both 64-bit and `_32` aliases are explicitly wired here.
