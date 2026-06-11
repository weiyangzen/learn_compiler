# Research: sources/bpf-next/arch/arm/mach-footbridge/include/mach/uncompress.h

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/include/mach/uncompress.h`
- Purpose: decompressor-stage serial output for FootBridge/NetWinder kernels.
- Important symbols: `putc()`, `flush()`, `DC21285_BASE`, `SER0_BASE`, `arch_decomp_setup()`.
- Dependencies/integration/risk: runs before full kernel init with machine-type branching; raw polling IO can hang if boot environment or machine detection is wrong.
