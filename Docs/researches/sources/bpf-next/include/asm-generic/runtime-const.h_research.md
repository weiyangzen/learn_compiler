# Research: sources/bpf-next/include/asm-generic/runtime-const.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/runtime-const.h`
- Purpose: fallback runtime-constant API when an arch lacks special support.
- Key symbols: `runtime_const_ptr`, `runtime_const_shift_right_32`, `runtime_const_init`.
- Dependencies/integration: lets users write against runtime-const interfaces without arch-specific patching.
- Risks/study notes: all operations devolve to normal symbol access, so there is no dynamic patching or late binding here.
