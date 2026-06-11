# Research: sources/bpf-next/include/asm-generic/codetag.lds.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/codetag.lds.h`
- Purpose: linker-script helpers for codetag sections, currently focused on memory-allocation profiling.
- Key symbols/config: `IF_MEM_ALLOC_PROFILING`, `SECTION_WITH_BOUNDARIES`, `CODETAG_SECTIONS()`, `MOD_SEPARATE_CODETAG_SECTIONS()`.
- Dependencies/integration: consumed from linker scripts; emits `__start_*` / `__stop_*` boundaries for module and built-in sections.
- Risks/study notes: section names and boundaries are ABI-like between linker script and runtime scanners; config-gated omission removes sections entirely.
