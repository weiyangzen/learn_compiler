# Research: sources/bpf-next/tools/arch/x86/include/uapi/asm/bitsperlong.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/bitsperlong.h`
- UAPI compile-time selection of `__BITS_PER_LONG`: 64 for native x86-64, otherwise 32, then includes `asm-generic/bitsperlong.h`.
- Integration role is keeping user-visible architecture word size definitions consistent across native 64-bit, x32/ILP32, and 32-bit builds. Risk is mostly build-configuration sensitivity.
