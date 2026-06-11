# Research: sources/bpf-next/arch/alpha/include/uapi/asm/socket.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/socket.h`
- Purpose: defines Alpha socket option numbers, especially `SOL_SOCKET` and `SO_*` values kept compatible with OSF/1 where useful.
- Dependencies/integration/risk/study notes: depends on `linux/posix_types.h` and Alpha `sockios.h`; userland aliasing between `*_OLD` and `*_NEW` timestamp/timeout options is selected via word size and `time_t` width. This file is ABI-critical because numeric option values are externally observable and the time32/time64 transition logic is easy to get wrong.
