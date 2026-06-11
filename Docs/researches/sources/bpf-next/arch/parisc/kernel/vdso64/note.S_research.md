# Research: sources/bpf-next/arch/parisc/kernel/vdso64/note.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso64/note.S`
- Purpose/integration: Reuses the 32-bit note source for the 64-bit vDSO build.
- Key symbols/deps/risks/study notes: literally `#include "../vdso32/note.S"`, so note payload stays synchronized across both ABIs. The dependency is explicit source reuse rather than duplication.
