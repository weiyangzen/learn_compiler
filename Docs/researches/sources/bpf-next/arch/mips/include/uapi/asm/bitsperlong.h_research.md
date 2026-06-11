# Research: sources/bpf-next/arch/mips/include/uapi/asm/bitsperlong.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/bitsperlong.h`
- UAPI definition of `__BITS_PER_LONG` from `_MIPS_SZLONG`, then defers to asm-generic helpers.
- Integration role: propagates ABI word size into userspace-visible type/layout logic.
- Study note: tightly coupled to the selected MIPS ABI.
