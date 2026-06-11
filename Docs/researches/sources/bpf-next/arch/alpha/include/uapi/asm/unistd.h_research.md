# Research: sources/bpf-next/arch/alpha/include/uapi/asm/unistd.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/unistd.h`
- Purpose: defines Alpha syscall name aliases (`__NR_umount`, `__NR_osf_shmat`, `__NR_getpid/getuid/getgid`) and then includes `asm/unistd_32.h`.
- Dependencies/integration/risk/study notes: the aliases expose historical Alpha naming and “extra return value” syscalls. Risk is conceptual rather than mechanical: readers must remember that visible syscall names are not always the canonical generic ones.
