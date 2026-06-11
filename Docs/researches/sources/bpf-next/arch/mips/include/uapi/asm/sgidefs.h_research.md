# Research: sources/bpf-next/arch/mips/include/uapi/asm/sgidefs.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/sgidefs.h`
- Core UAPI definitions for MIPS ISA levels and calling-convention/ABI IDs.
- Important symbols: `_MIPS_ISA_*` and `_MIPS_SIM_*`; comment warns ISA values are not ordered subsets and should only be compared with `==`.
- Study note: foundational ABI header used by many other UAPI files.
