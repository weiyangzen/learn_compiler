# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-s390.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-s390.h`
- Purpose: s390 backend glue: trap signature, barriers, metadata emission, comparison/store helpers, and template instantiation.
- Important symbols: `RSEQ_SIG`, `LONG_L/S/CMP/...`, `RSEQ_ASM_DEFINE_ABORT`, `RSEQ_ASM_DEFINE_CMPFAIL`.
- Dependencies/integration: included from `rseq.h`; provides the macro vocabulary consumed by `rseq-s390-bits.h`.
- Risks: uses `rseq_barrier()` in acquire/release helpers rather than stronger custom fences in some cases; that is intentional within s390’s model but easy to misread. Only 64-bit style long ops are defined here.
- Study notes: comment “s390 is TSO” in the bits file explains why release variants do not need extra fences.
