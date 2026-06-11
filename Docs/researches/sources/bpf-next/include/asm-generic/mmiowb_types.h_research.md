# Research: sources/bpf-next/include/asm-generic/mmiowb_types.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/mmiowb_types.h`
- Purpose: type definition for per-CPU MMIO write-barrier tracking state.
- Key symbols: `struct mmiowb_state { nesting_count, mmiowb_pending }`.
- Dependencies/integration: used by `mmiowb.h`.
- Risks/study notes: layout is simple but per-CPU and hot-path sensitive.
