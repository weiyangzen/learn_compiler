# Research: sources/bpf-next/arch/s390/include/asm/vdso/gettimeofday.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/vdso/gettimeofday.h`
Defines s390 VDSO time capabilities, hardware counter extraction from TOD, and fallback syscall wrappers for `clock_gettime`, `gettimeofday`, and `clock_getres`. The key integration point is `vd->arch_data.tod_delta`, which shifts raw TOD into VDSO timekeeping space.
