# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/shmbuf.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/shmbuf.h`
Purpose: defines PowerPC shared-memory descriptor structures (`shmid64_ds`, `shminfo64`) with 32/64-bit time-field layout differences. Dependencies/integration: SysV SHM ABI; risk/study note: explicit spare fields preserve structure size/compatibility.
