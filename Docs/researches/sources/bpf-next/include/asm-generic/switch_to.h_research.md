# Research: sources/bpf-next/include/asm-generic/switch_to.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/switch_to.h`
- Purpose: generic `switch_to` macro wrapper around out-of-line context switch routine.
- Key symbols: extern `__switch_to()`, macro `switch_to(prev, next, last)`.
- Dependencies/integration: scheduler/task switch path uses this contract.
- Risks/study notes: correctness depends on assembly implementation of `__switch_to`; macro preserves conventional calling shape.
