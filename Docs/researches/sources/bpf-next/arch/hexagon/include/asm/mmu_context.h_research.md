# Research: sources/bpf-next/arch/hexagon/include/asm/mmu_context.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/mmu_context.h`
Implements `switch_mm`/`activate_mm` for Hexagon by copying kernel PGD entries forward when generation changed and calling `__vmnewmap()` with the new page-table base. It assumes VM-backed MMU management and includes generic mm hooks/context helpers. Risk is that generation-based kernel mapping sync must stay coherent with PGD mutation elsewhere.
