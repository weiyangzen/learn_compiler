# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-or1k-bits.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-or1k-bits.h`
- Purpose: OpenRISC backend implementation of rseq primitives, including `rseq_offset_deref_addv`.
- Important symbols: template-generated compare/store/add/memcpy routines; `RSEQ_ARCH_HAS_OFFSET_DEREF_ADDV` is defined here.
- Dependencies/integration: included by `rseq-or1k.h`; depends on OR1K helper macros such as `RSEQ_ASM_OP_R_DEREF_ADDV`.
- Risks: fewer mainstream users means backend drift is possible; correctness relies on custom branch-delay-slot aware asm macros.
- Study notes: presence of `offset_deref_addv` matters because `param_test.c` gates the membarrier test on this capability.
