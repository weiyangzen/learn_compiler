# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/errno.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/errno.h`
Purpose: imports generic errno values but overrides `EDEADLOCK` to 58. Dependencies/integration: user ABI compatibility layer; risk/study note: the explicit undef/redef shows PowerPC diverges from generic numbering here.
