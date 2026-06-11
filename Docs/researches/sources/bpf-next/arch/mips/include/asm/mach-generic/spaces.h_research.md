# Research: sources/bpf-next/arch/mips/include/asm/mach-generic/spaces.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-generic/spaces.h`
Purpose: core MIPS address-space layout defaults for 32-bit and 64-bit machines. It defines `PHYS_OFFSET`, `CAC_BASE`, `UNCAC_BASE`, `IO_BASE`, `MAP_BASE`, `HIGHMEM_START`, conversion helpers, and `PAGE_OFFSET`, integrating all machine memory models with the generic kernel MM code. Risks/study: many machine headers override subsets of these macros before inclusion, so include order is significant.
