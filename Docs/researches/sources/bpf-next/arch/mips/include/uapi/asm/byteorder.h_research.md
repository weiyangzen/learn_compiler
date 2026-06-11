# Research: sources/bpf-next/arch/mips/include/uapi/asm/byteorder.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/byteorder.h`
- Userspace-visible endian selection for MIPS, including Linux big- or little-endian byteorder headers.
- Build fails if neither `__MIPSEB__` nor `__MIPSEL__` is set.
- Study note: foundational include for all endian-sensitive UAPI structs.
