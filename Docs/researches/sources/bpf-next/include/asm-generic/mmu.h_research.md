# Research: sources/bpf-next/include/asm-generic/mmu.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/mmu.h`
- Purpose: generic `mm_context_t` for NOMMU systems.
- Key symbols/config: `mm_context_t` with `end_brk` and optional FDPIC loadmap fields.
- Dependencies/integration: used in `mm_struct` for NOMMU architectures.
- Risks/study notes: MMU-capable arches need their own richer context type.
