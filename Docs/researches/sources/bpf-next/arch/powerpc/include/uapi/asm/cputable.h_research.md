# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/cputable.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/cputable.h`
Purpose: publishes PowerPC `AT_HWCAP`/`AT_HWCAP2` feature bits to user space. Dependencies/integration: consumed by libc/JITs/runtime dispatchers; risk/study note: comments warn that future allocations need firmware coordination, underscoring that these bit positions are stable ABI.
