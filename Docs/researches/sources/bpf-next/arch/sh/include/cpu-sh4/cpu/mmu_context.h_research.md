# Research: sources/bpf-next/arch/sh/include/cpu-sh4/cpu/mmu_context.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/mmu_context.h`
- Purpose/key symbols: SH-4 MMU register map and control bits: PTEH/PTEL/TTB/TEA/PTEA/PTEAEX/MMUCR, TLB arrays, MMUCR feature bits (`AT`, `TI`, `SE`, `AEX`, `ME`, `SQMD`), init constant, and trap event registers.
- Dependencies/integration/risks: Backend for generic MMU context/TLB code on SH-4/SH-4A. Risk is very high because these are the architectural control registers for address translation.
