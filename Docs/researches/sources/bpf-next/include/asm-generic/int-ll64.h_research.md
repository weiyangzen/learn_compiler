# Research: sources/bpf-next/include/asm-generic/int-ll64.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/int-ll64.h`
- Purpose: canonical integer typedefs/macros for ABIs using `long long` as 64-bit type.
- Key symbols: `s8/u8/.../u64` typedefs, `S*_C`/`U*_C` literal macros, includes UAPI base types.
- Dependencies/integration: foundational type header used across arch and core code.
- Risks/study notes: this file shapes kernel scalar type expectations; assembly gets reduced literal macros only.
