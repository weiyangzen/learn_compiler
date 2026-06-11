# Research: sources/bpf-next/arch/arm/include/asm/sparsemem.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/sparsemem.h`
Purpose: ARM defaults for sparsemem physical addressing geometry. Key symbols/config: default `MAX_PHYSMEM_BITS` 36 and `SECTION_SIZE_BITS` 28 unless overridden by machine memory header. Dependencies/integration: generic sparsemem config picks these up. Risks/study notes: mismatch with actual platform map would break sparse section sizing, so platform overrides matter.
