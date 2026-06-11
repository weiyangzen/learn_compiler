# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-bits-template.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-bits-template.h`
- Purpose: maps template mode macros to a suffix and field/offset selection for generated function names.
- Important symbols: `RSEQ_TEMPLATE_CPU_ID_OFFSET`, `RSEQ_TEMPLATE_CPU_ID_FIELD`, `RSEQ_TEMPLATE_SUFFIX`, `RSEQ_TEMPLATE_IDENTIFIER(x)`.
- Dependencies/integration: first include in each `rseq-*-bits.h`; bridges generic API variants (`cpu_id`, `mm_cid`, or none; relaxed vs release) to concrete symbol names such as `rseq_addv_relaxed_cpu_id`.
- Risks: wrong suffix mapping would mis-dispatch the generic wrappers in `rseq.h`. Error branches intentionally block direct inclusion.
- Study notes: understanding this file makes the generated symbol matrix in `rseq.h` much easier to follow.
