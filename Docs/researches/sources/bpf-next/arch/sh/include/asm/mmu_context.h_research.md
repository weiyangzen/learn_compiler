# Research: sources/bpf-next/arch/sh/include/asm/mmu_context.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/mmu_context.h`
- Purpose/key symbols: SH MMU context/ASID lifecycle. Defines ASID/version masks, `cpu_context`, `cpu_asid`, `get_mmu_context()`, `init_new_context()`, `activate_context()`, `switch_mm()`, and MMU enable/disable helpers.
- Dependencies/integration/risks: Depends on CPU MMU backend, TLB flush, uaccess/mm types, raw MMU registers, SMP CPU masks, and `asm/io.h`; integrates directly into context-switch and fault paths. Risks are ASID wrap correctness, TLB flush timing, and the split between MMU and NOMMU builds.
