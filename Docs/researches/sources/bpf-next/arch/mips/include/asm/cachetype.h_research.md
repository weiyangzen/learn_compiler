# Research: sources/bpf-next/arch/mips/include/asm/cachetype.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/cachetype.h`
Purpose: trivial helper exposing whether the CPU D-cache aliases. Key symbol: `cpu_dcache_is_aliasing()`. Integration: thin wrapper over `cpu_has_dc_aliases` for generic code.
