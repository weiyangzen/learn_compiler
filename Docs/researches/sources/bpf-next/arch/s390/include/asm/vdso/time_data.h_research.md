# Research: sources/bpf-next/arch/s390/include/asm/vdso/time_data.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/vdso/time_data.h`
Defines the s390-specific arch extension stored in VDSO time data: `struct arch_vdso_time_data { __s64 tod_delta; }`. This file is small but central to VDSO TOD normalization.
