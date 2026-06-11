# Research: sources/bpf-next/include/asm-generic/simd.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/simd.h`
- Purpose: generic predicate for whether SIMD instructions/registers may be used in current context.
- Key symbols: `may_use_simd()` returning `!in_interrupt()`.
- Dependencies/integration: depends on scheduler/preemption headers and interrupt-context detection.
- Risks/study notes: intentionally conservative default; arches with lazy save/restore or kernel SIMD management may need stricter rules.
