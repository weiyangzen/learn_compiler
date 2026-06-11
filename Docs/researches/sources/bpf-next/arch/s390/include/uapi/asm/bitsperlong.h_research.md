# Research: sources/bpf-next/arch/s390/include/uapi/asm/bitsperlong.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/bitsperlong.h`
Declares `__BITS_PER_LONG 64` and then includes the generic bitsperlong header. This fixes the user-visible data-model expectation for s390.
