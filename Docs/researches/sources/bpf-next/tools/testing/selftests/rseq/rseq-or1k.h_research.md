# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-or1k.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-or1k.h`
- Purpose: OpenRISC backend glue with signature, barriers, metadata macros, instruction helpers, and template instantiation.
- Important symbols: `RSEQ_SIG`, `RSEQ_ASM_TMP_REG_*`, `RSEQ_ASM_OP_*`, especially `RSEQ_ASM_OP_R_BAD_MEMCPY` and `RSEQ_ASM_OP_R_DEREF_ADDV`.
- Dependencies/integration: included by `rseq.h`; consumed by `rseq-or1k-bits.h`.
- Risks: uses multiple reserved registers and explicit manual address construction; any assembler syntax drift would be costly to diagnose.
- Study notes: this header exposes the minimum backend contract needed by the common template bodies.
