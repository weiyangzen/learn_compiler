# Research: sources/bpf-next/arch/x86/kernel/ebda.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/ebda.c`
Reserves BIOS/EBDA-related low memory conservatively before normal allocation proceeds. The single exported routine `reserve_bios_regions()` derives a BIOS start from `0x413`, clamps it to sane ranges, optionally lowers it to the EBDA base from `get_bios_ebda()`, and reserves `[bios_start, 1MB)` in memblock. Dependencies are `x86_platform.legacy.reserve_bios_regions`, low-level EBDA lookup, and memblock reservation. Integration role is protecting firmware/DMA-sensitive low memory from kernel allocations; risks are necessarily heuristic behavior on broken firmware, but the code intentionally prefers over-reservation to corruption. Study note: paravirt can disable this entirely via the platform hook.
