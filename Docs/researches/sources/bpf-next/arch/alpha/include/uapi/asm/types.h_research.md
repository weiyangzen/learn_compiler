# Research: sources/bpf-next/arch/alpha/include/uapi/asm/types.h

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/types.h`
- Purpose: selects Alpha userspace integer model headers, preserving historical `l64` behavior unless `__SANE_USERSPACE_TYPES__` or `__KERNEL__` requests `ll64`.
- Dependencies/integration/risk/study notes: this is an ABI compatibility switch, not a normal type header. Study note: Alpha kept legacy userspace types after the kernel moved internally, so type-width assumptions need to be checked carefully in mixed headers.
