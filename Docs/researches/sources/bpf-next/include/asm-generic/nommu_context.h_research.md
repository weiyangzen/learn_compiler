# Research: sources/bpf-next/include/asm-generic/nommu_context.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/nommu_context.h`
- Purpose: generic NOMMU context-switch glue layered on `mm_hooks` and `mmu_context`.
- Key symbols: no-op `switch_mm()`, includes `asm-generic/mmu_context.h`.
- Dependencies/integration: used by NOMMU architectures instead of full MMU context handling.
- Risks/study notes: correct only because NOMMU lacks address-space switching.
