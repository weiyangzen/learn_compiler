# Research: sources/bpf-next/arch/s390/include/uapi/asm/statfs.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/statfs.h`
Defines `struct statfs` and `struct statfs64` directly instead of using the generic header because of mixed integer sizes in 64-bit mode. The visible risk is exactly that ABI quirk: consumers cannot assume generic struct layout.
