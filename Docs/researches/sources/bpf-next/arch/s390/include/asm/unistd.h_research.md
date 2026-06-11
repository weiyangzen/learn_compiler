# Research: sources/bpf-next/arch/s390/include/asm/unistd.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/unistd.h`
Architecture syscall-policy header importing UAPI numbers, defining `NR_syscalls`, and opting into many legacy syscall implementations with `__ARCH_WANT_*` flags. It is mostly configuration glue for generic syscall tables.
