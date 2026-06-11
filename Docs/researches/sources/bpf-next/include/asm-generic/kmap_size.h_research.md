# Research: sources/bpf-next/include/asm-generic/kmap_size.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/kmap_size.h`
- Purpose: defines `KM_MAX_IDX` for local kmap slot counts.
- Key symbols/config: `KM_MAX_IDX` is `33` with `CONFIG_DEBUG_KMAP_LOCAL`, else `16`.
- Dependencies/integration: affects per-task/local mapping slot allocation.
- Risks/study notes: debug mode reserves guard pages and changes slot geometry, so code relying on fixed counts should not hardcode them.
