# Research: sources/bpf-next/arch/x86/include/asm/kasan.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/kasan.h`
Defines x86 KASAN shadow geometry and early/init/population hooks. It connects generic KASAN instrumentation to x86 virtual-address layout; the key constants are `KASAN_SHADOW_START/END`, derived from the kernel virtual mask shift.
