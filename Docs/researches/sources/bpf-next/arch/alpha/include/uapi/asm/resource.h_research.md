# Research: sources/bpf-next/arch/alpha/include/uapi/asm/resource.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/resource.h`
- Purpose: overrides Alpha-specific `RLIMIT_*` numbering/order and defines `RLIM_INFINITY`.
- Dependencies/integration/risk/study notes: extends `asm-generic/resource.h`, so only the first four IDs and infinity encoding are arch-specific here. Risk is pure ABI compatibility: userland built against different resource numbering would mis-handle limits.
