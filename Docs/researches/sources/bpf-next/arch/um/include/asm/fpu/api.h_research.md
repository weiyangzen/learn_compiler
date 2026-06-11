# Research: sources/bpf-next/arch/um/include/asm/fpu/api.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/fpu/api.h`
- Purpose: dummy kernel FPU API so x86-optimized routines can be reused in UML.
- Important symbols: no-op `kernel_fpu_begin()`, `kernel_fpu_end()`, `irq_fpu_usable()`.
- Dependencies/integration: consumed by code expecting normal kernel FPU guards.
- Risks/study notes: these stubs assume no special host-side FPU save/restore is needed here.
