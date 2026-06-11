# Research: sources/bpf-next/arch/s390/include/uapi/asm/hypfs.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/hypfs.h`
Defines debugfs/hypfs binary interfaces for `diag_304` and `diag_0c`. The interesting part is the explicit packed header/data formats meant for user parsing rather than ioctl-by-field access.
