# Research: sources/bpf-next/arch/s390/kernel/diag/diag_ioctl.h

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/diag/diag_ioctl.h`
- Private header declaring the `/dev/diag` ioctl backend functions for DIAG 0x324 PIB access and DIAG 0x310 memory-topology access.
- Integration role is simple internal dispatch coupling between `diag_misc.c` and the two provider files.
