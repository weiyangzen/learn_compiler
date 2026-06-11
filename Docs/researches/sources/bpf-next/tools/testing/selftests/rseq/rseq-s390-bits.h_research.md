# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-s390-bits.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-s390-bits.h`
- Purpose: s390 implementation of rseq primitives for compare/store, add, two-compare store, try-store+store, and try-memcpy+store.
- Important symbols: template-generated functions using `LONG_*` macros and explicit teardown for memcpy scratch recovery.
- Dependencies/integration: included by `rseq-s390.h`; uses `r0`/`r1` scratch registers and parent macros for failure sections.
- Risks: s390 uses separate failure sections and `jg` branches in abort/cmpfail paths; correctness depends on assembler/linker handling and TSO assumptions for release variants.
- Study notes: compare/store paths are relatively direct; memcpy paths are more instructive because they show restart-safe restoration obligations.
